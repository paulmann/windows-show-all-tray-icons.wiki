# How It Works: registry mechanics and the watcher

## The store Windows really uses

Since Windows 10 1703 (build 15063), per-icon tray visibility lives in:

```
HKEY_CURRENT_USER\Control Panel\NotifyIconSettings\{<icon-id>}
```

| Value | Type | Meaning |
|---|---|---|
| `IsPromoted` | `REG_DWORD` | **1** = always visible on the taskbar; **0** = hidden in the overflow flyout. This is exactly what the Settings toggle writes. |
| `ExecutablePath` | `REG_SZ` | Owning executable (absent for some system entries) |
| `IconResource` | `REG_SZ` | Icon resource string, e.g. `C:\App\app.exe,-101` |
| `IconSnapshot` | `REG_BINARY` | Last rendered bitmap of the icon |
| `LastNotificationAddedTime` | `REG_QWORD` | FILETIME (UTC) of last notification |
| `InitialTimeElapsed` | `REG_QWORD` | Registration bookkeeping |

> [!NOTE]
> Subkey names are usually GUIDs. They identify an *icon registration*, not strictly
> an executable — one app can own several entries (multiple icons).

### Applying changes live

Explorer usually honors external `IsPromoted` writes without a restart (icons move on
the next tray refresh). When it does not — observed on some Windows 11 24H2+ builds,
during fast user switching, or after layout caching — a shell restart applies
everything immediately. All editions offer a safe restart: kill every `explorer.exe`
(the shell auto-restarts in ~2 s), wait, and start it manually if Windows did not.

## Correct vs wrong paths

A recurring source of broken tweaks (including this repo's pre-7.0 files) is writing
values to keys Windows never reads:

| Intent | Correct location | Common wrong location |
|---|---|---|
| Per-icon visibility | `HKCU\Control Panel\NotifyIconSettings\{id}\IsPromoted` | `HKCU\...\Explorer\NotifyIconSettings\...` (does not exist) |
| Legacy show-all switch | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\EnableAutoTray` | (same key, but treated as the *only* mechanism — insufficient) |
| System-icon hide policies | `HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer\HideSCA*` | `HKCU\...\CurrentVersion\Explorer\HideSCA*` (ignored) |
| Pre-1703 icon cache | `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\TrayNotify` | deleting it blindly as a "fix" |

v7 writes only the correct locations and removes stale `HideSCA* = 1` policies from
the Policies path during `Enable-AllTrayIcons`.

## The watcher (event-driven guard)

The guard arms a registry change notification on the `NotifyIconSettings` subtree and
wakes up the moment Explorer touches it:

```mermaid
flowchart TD
    A[Arm RegNotifyChangeKeyValue<br/>NAME | LAST_SET, async] --> B{Wait}
    B -- change signaled --> C[Debounce ~400 ms<br/>let write bursts settle]
    B -- interval timeout --> D[Consistency heartbeat]
    B -- cancellation --> Z[Stop cleanly]
    C --> E[Scan subtree]
    D --> E
    E --> F{New subkeys?}
    F -- yes --> G[Report discovery]
    F --> H{Hidden and not excluded?}
    H -- yes --> I[IsPromoted = 1<br/>log + event/balloon]
    H -- no --> J[Idle]
    I --> K{Auto-restart Explorer enabled<br/>and cooldown 60 s passed?}
    K -- yes --> L[Safe Explorer restart]
    K -- no --> A
    L --> A
    G --> A
    J --> A
```

Implementation notes:

- **Notification API:** `advapi32!RegNotifyChangeKeyValue` with
  `REG_NOTIFY_CHANGE_NAME (0x1) | REG_NOTIFY_CHANGE_LAST_SET (0x4)`, asynchronous on a
  `ManualResetEvent`. If arming fails (e.g. `ERROR_KEY_DELETED` 1018 after key
  recreation), the guard reopens the key and falls back to polling for that cycle.
- **Debounce:** 400 ms default (configurable) so Explorer's multi-write registration
  bursts collapse into one scan.
- **Reentrancy:** scans are guarded by an interlocked flag; bursts of events collapse
  into a single pass.
- **Exclusions:** executable names, full paths or `*wildcards*` that the guard never
  promotes — your intentionally-hidden apps stay hidden.
- **Cooldowns:** optional auto Explorer restart is rate-limited to once per 60 s.
- **Polling fallbacks:** the BAT edition's `watch` loop and the watcher's
  `-UsePolling` / GUI "disable event-driven" setting scan on a timer instead.

Where each edition implements it: GUI service `IconGuardService` + `RegistryMonitor`;
PowerShell `Start-TrayIconWatcher` (foreground or `-AsJob` thread job); BAT
`:WATCH_LOOP` with `SCAN_AND_PROMOTE`.

## Secondary mechanisms (belt-and-suspenders)

| Mechanism | Role in v7 |
|---|---|
| `EnableAutoTray = 0` | Legacy switch; harmless, helps a few legacy shell components; never the primary mechanism |
| `HideSCA*` cleanup | Removes stale *hide* policies from the correct Policies path |
| `TrayNotify` cache reset | Explicit repair command (`Reset-TrayIconCache`) for phantom/stale icons; never automatic |

## Autostart

Both GUI and headless watcher register the same HKCU Run value:

```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
    TrayIconGuard = "C:\...\TrayIconGuard.exe" --minimized
```

The PowerShell watcher variant stores `pwsh.exe -NoProfile -WindowStyle Hidden
-EncodedCommand <base64>` — immune to quoting bugs in Run values. The GUI Settings
tab, `Install-TrayIconAutostart` / `Uninstall-TrayIconAutostart`, and the installer
task manage the same value, so editions never fight each other.

## Related

- [The Problem](The-Problem) — why one-shot fixes decay
- [Architecture](Architecture) — component-level view of all three editions
- [CLI Reference](CLI-Reference) — watcher parameters and flags
