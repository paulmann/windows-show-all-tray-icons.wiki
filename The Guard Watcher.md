# The Guard Watcher

The watcher — called the *guard* in the UI and in code — is the component that makes
“show all tray icons” stick: it reconciles `HKCU\Control Panel\NotifyIconSettings` against
the desired visibility whenever the store changes. This page documents its design as
implemented at commit `124e849`, every timing knob with its exact range, the three
visibility modes, the statistics it exposes, and — with full transparency — a defect in the
published source that makes the event-driven path inert by default, together with the patch
shipped alongside this wiki.

---

## Contents

- [Design as implemented](#design-as-implemented)
- [Visibility modes](#visibility-modes)
- [Timing knobs and their exact ranges](#timing-knobs-and-their-exact-ranges)
- [Statistics and events](#statistics-and-events)
- [Pause, resume and manual passes](#pause-resume-and-manual-passes)
- [Known defect: the armed event is never waited on](#known-defect-the-armed-event-is-never-waited-on)
- [The shipped fix and how to verify it](#the-shipped-fix-and-how-to-verify-it)
- [See also](#see-also)

---

## Design as implemented

The guard is one worker thread plus a small state struct, both behind an SRWLOCK
(`src/core/guard.cpp`):

1. **Arm** — open `HKCU\Control Panel\NotifyIconSettings` read-only and call
   `RegNotifyChangeKeyValue` with `bWatchSubtree = TRUE`,
   `REG_NOTIFY_CHANGE_NAME | REG_NOTIFY_CHANGE_LAST_SET`, an auto-reset event and
   asynchronous delivery. The notification is one-shot: the watch is re-armed after every
   pass and after every paused iteration.
2. **Wait** — block on the stop event with a timeout taken from `settings.guard.pollMs`
   (`INFINITE` when `pollMs` is `0`).
3. **Debounce** — after waking, wait `settings.guard.debounceMs` more (clamped 50–5000 on
   load, default 400) so that burst writes from an application registering several icons
   settle into one pass.
4. **Pass** — rescan the store and reconcile per the visibility mode (below); write
   `IsPromoted` only where it differs; log an `EVENT promoted N icon(s): …` line; emit a
   UI event `"N|name1, name2"` (names truncated past 160 characters).
5. **Optional shell restart** — if `autoRestartExplorer` is on, at least two consecutive
   passes changed something, and `explorerCooldownSec` (floor 10 s, default 60 s) elapsed
   since the last restart, restart Explorer and emit an `ExplorerRestarted` event.
6. **Loop** — re-arm and wait again. `Stop()` signals the stop event and joins with a 4 s
   budget.

```mermaid
flowchart TD
    A["ArmRegistryWatch<br/>RegNotifyChangeKeyValue"] --> B["wait: stop event<br/>timeout = pollMs or INFINITE"]
    B -->|stopped| Z["exit thread"]
    B -->|timeout| C["debounce wait"]
    C -->|paused?| A
    C --> D["RunPass: rescan + reconcile"]
    D --> E{"changed and<br/>auto-restart armed?"}
    E -->|yes| F["Explorer restart<br/>with cooldown"]
    E -->|no| A
    F --> A
```

> [!IMPORTANT]
> Step 2 in the published source waits on the **stop event only**. The registry event from
> step 1 is signaled by the operating system but is not part of any wait set — see
> [Known defect](#known-defect-the-armed-event-is-never-waited-on) below. The diagram shows
> the implemented control flow, warts included.

## Visibility modes

Set from the tray menu radios, the Guard page, or `--mode <value>`; stored as
`guard.displayMode` (`full` | `custom` | anything else normalizes to `custom`).

| Mode | Desired state per icon | Use case |
|---|---|---|
| `full` | promoted | “show everything, always” |
| `custom` (default) | promoted unless the executable matches an exclusion wildcard or the icon id is in `icons.userHidden` | per-icon control |
| `compact` | promoted only for TrayIconGuard's own registration (`guard::OwnIconId`, matched by module path) | minimal taskbar |

Changing the mode saves settings, logs an event, and runs an immediate reconcile pass so
the effect is visible at once (`guard::SetDisplayMode`).

Exclusions are case-insensitive wildcards matched against both the file name and the full
executable path (`store::IsExcluded`), e.g. `onedrive.exe` or `*teams*`.

## Timing knobs and their exact ranges

| Setting (settings.json) | UI control | Values | Default | Load-time clamp |
|---|---|---|---|---|
| `guard.debounceMs` | Guard → Debounce segment | 200 / 400 / 800 / 1500 ms | 400 | 50–5000 |
| `guard.pollMs` | Guard → Polling fallback segment | 0 (off) / 2000 / 5000 / 15000 ms | 0 | ≥ 0 |
| `guard.autoRestartExplorer` | Guard → toggle | bool | false | — |
| `guard.explorerCooldownSec` | Guard → Cooldown segment | 30 / 60 / 120 / 300 s | 60 | ≥ 10 |
| `guard.enabled` | Guard → master toggle; first run forces true | bool | true | — |
| `guard.legacyBelt` | Guard → repairs toggle | bool | true | — |

With `pollMs = 0` the intended semantics are “event-driven only”; with `pollMs > 0` the
loop wakes on the poll timer (this is the path that actually reconciles in the published
builds — see the defect).

## Statistics and events

`guard::Stats` (read under lock) powers the Guard page statistics card and the status bar:
`running`, `paused`, `promotionsSession`, `passes`, `lastChangeTick`, `lastEventTime`
(local `SYSTEMTIME`), `startTick` for uptime. Event kinds emitted to the UI sink:
`Started`, `Stopped`, `Paused`, `Resumed`, `Promoted` (payload `N|names`), `Discovered`,
`ExplorerRestarted`, `Error`. The UI marshals them with a registered window message
(`TrayIconGuard.GuardEvent.v8`, `WM_APP+1` fallback) and a heap-copied payload the UI
thread deletes; the tray icon shows a balloon on `Promoted` when
`behavior.notifications` is on, and its state dot turns green (guarding) or amber (paused).

## Pause, resume and manual passes

- Pause/Resume: tray menu item, Dashboard button, Guard master toggle, or
  `--toggle-guard` IPC to a running instance. A paused guard still re-arms its watch each
  iteration but skips passes.
- Manual pass: `--promote-all` (CLI), Dashboard *Promote all now*, Icons page *Promote
  all*, tray menu *Promote all now*. All route through `guard::PromoteAllNow`, which runs
  one reconcile pass off-thread-safe and returns the change count; UI variants create an
  automatic snapshot first when `behavior.autoBackup` is on.
- `--restore-defaults` deletes every `IsPromoted` value and removes the legacy belt,
  handing control back to Windows.

## Known defect: the armed event is never waited on

In `src/core/guard.cpp` (`ThreadProc`) the wait is:

```cpp
const DWORD pollMs = static_cast<DWORD>(settings::Get().pollMs);
const DWORD timeout = pollMs > 0 ? pollMs : INFINITE;
const DWORD wait = WaitForSingleObject(g_stopEvent, timeout);
```

`g_regEvent` — the event handed to `RegNotifyChangeKeyValue` in `ArmRegistryWatch` — never
appears in any wait. Consequences, traced:

- With the default `pollMs = 0`, after arming, the thread blocks on the stop event
  indefinitely: no pass ever runs, no icon is ever re-promoted, statistics stay at zero
  passes. The guard *reports* “guarding” (green dot, `running = true`).
- With `pollMs > 0` the loop works, but as a pure poller: the event-driven behavior
  documented since v7 is not what executes.
- `--watch` inherits the same loop, so headless deployments are affected identically.

The defect is invisible on unsupported stores (the thread logs
`guard cannot start: NotifyIconSettings store absent` and never starts) and invisible in
short smoke tests; it manifests exactly as the decay problem the project exists to solve —
silently, days later.

A secondary robustness issue sits in `Stop()`: the stop and registry event handles are
closed after a 4 s join budget even if the worker is still inside a pass, leaving a window
where the thread waits on closed handles.

## The shipped fix and how to verify it

The fix bundle shipped with this wiki (`fixes/` directory, file
`fixes/FIXED-FILES/src/core/guard.cpp`) changes the wait to include the registry event and
makes `Stop()` close handles only after a successful join:

```cpp
HANDLE handles[2] = { g_stopEvent, g_regEvent };
const DWORD wait = WaitForMultipleObjects(2, handles, FALSE, timeout);
if (wait == WAIT_OBJECT_0) break;          // stop requested
// WAIT_OBJECT_0+1 (registry change) or WAIT_TIMEOUT (poll) both fall through
```

Because `g_regEvent` is auto-reset, a burst of registry activity collapses into a single
wake, and the existing debounce then coalesces the work — event-driven semantics with the
poll timer retained as a safety net (`pollMs > 0` still bounds the maximum reconcile
latency).

Verification recipe (any Windows 10 1703+/11 machine):

```powershell
# 1. build the patched tree (see [[Building from Source]])
# 2. with default settings (pollMs 0), register a test tray icon or restart an app
#    whose icon Explorer hides; on the unpatched build the Guard page "passes" counter
#    stays 0 and the icon remains hidden; on the patched build:
#    - Activity shows "EVENT promoted 1 icon(s): <name>" within ~0.5 s
#    - Guard statistics "passes" increments
# 3. TrayIconGuard.exe --status shows promoted count back at the expected value
```

---

## See also

- [[How Tray Visibility Works]] — why reconciliation is necessary at all
- [[Configuration Reference]] — full `guard.*` key table with clamps
- [[Command-Line Interface]] — `--watch`, `--promote-all`, `--toggle-guard`, `--mode`
- [[Troubleshooting]] — “icons hid again” decision tree
- [[Architecture]] — thread model and event marshalling
