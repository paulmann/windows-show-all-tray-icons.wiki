# The Problem: why tray icons hide — and why "fixes" stop working

## What users see

Windows 10 and 11 collapse most notification-area icons into the overflow flyout
(the `^` chevron near the clock). Apps you rely on — messengers, VPN clients, sync
tools, audio utilities — disappear from the taskbar until you dig them out. The
Settings app offers a per-icon toggle, but with 20+ icons that is tedious, and it
does not stick (read on).

## What Windows actually does

Every tray icon registration is remembered per user in the registry:

```
HKEY_CURRENT_USER\Control Panel\NotifyIconSettings\{<icon-id>}
    IsPromoted          REG_DWORD   1 = visible on taskbar, 0 = hidden in overflow
    ExecutablePath      REG_SZ      owning executable
    IconResource        REG_SZ      e.g. C:\App\app.exe,-101
    IconSnapshot        REG_BINARY  last rendered bitmap
    LastNotificationAddedTime  REG_QWORD  FILETIME (UTC)
```

Explorer **re-creates and re-evaluates these subkeys every time an application
registers its tray icon**: at app start, after an app update, after a crash, at
logon. On re-registration Windows typically writes `IsPromoted = 0` unless it
decides the icon was "recently interactive". Your careful Settings toggles and
one-shot registry tweaks are therefore *overwritten by design*.

### The decay problem

This is the central insight behind v7:

```mermaid
sequenceDiagram
    participant App as Application (e.g. updater restarts it)
    participant Exp as explorer.exe
    participant Reg as NotifyIconSettings
    participant Fix as One-shot tweak / old scripts
    Fix->>Reg: IsPromoted = 1 (all icons)
    Note over Fix: "done" — script exits
    App->>Exp: Shell_NotifyIcon(NIM_ADD)
    Exp->>Reg: recreate subkey, IsPromoted = 0
    Exp->>Exp: icon moves to overflow
    Note over Reg: hours or days later:<br/>the "fix" has silently decayed
```

Any tool that only *sets* visibility once — registry files, old scripts, forum
tweaks, and the pre-7.0 versions of this very repository — loses within days on a
machine with actively updating software. The durable answer is a **guard**:
something that watches the store and re-promotes instantly. That is the watcher
([How It Works](How-It-Works#the-watcher-event-driven-guard)).

## A history of wrong approaches

| Approach | Why it fails (or misbehaves) |
|---|---|
| `EnableAutoTray = 0` alone | Legacy XP–Win7 "hide inactive icons" switch; modern Windows largely ignores it. Kept in v7 only as harmless belt-and-suspenders. |
| Deleting `TrayNotify\IconStreams` | Clears a pre-1703 cache; on Windows 11 often a no-op; wipes user choices; does not prevent decay. |
| Registry `.reg` files with invented paths | The pre-7.0 repo wrote `NotifyIconSettings` under `...\Explorer\` and `HideSCA*` outside `Policies\Explorer` — keys Windows never reads. See [correct vs wrong paths](How-It-Works#correct-vs-wrong-paths). |
| Taskbar layout blobs (`StuckRects3`) | Resolution/monitor-specific binary state; overwriting can corrupt taskbar layout on other displays. |
| "Group Policy / AllUsers" claims | No such policy exists for per-icon promotion; HKCU-only by design. Pre-7.0 "enterprise" modes were misleading. |
| Manual Settings toggles | Tedious at scale and overwritten on re-registration (the decay problem). |

## What a correct solution must provide

1. **Write the right value in the right place** — `IsPromoted` under
   `HKCU\Control Panel\NotifyIconSettings`, plus correct cleanup of legacy switches.
2. **Keep watching** — react to Explorer's resets within milliseconds, forever,
   across reboots (autostart).
3. **Respect user intent** — exclusions for apps that should stay hidden; per-icon
   control; reversible state (backup/restore, restore-defaults).
4. **Behave like software, not a hack** — exit codes, logs, `-WhatIf`, tests,
   documentation, no admin rights, no telemetry, no self-update phone-home.

v7 "Phoenix" implements all four; the pages in this wiki describe how.

## Related

- [How It Works](How-It-Works) — the registry store and watcher design
- [Editions](Editions) — three ways to run the guard
- [Independent Audits](Independent-Audits) — how these claims were verified on real Windows
