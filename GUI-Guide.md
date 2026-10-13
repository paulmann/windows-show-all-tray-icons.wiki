# GUI Guide: TrayIconGuard

The GUI is a tray-resident guard with a management window. This page walks every
surface; the settings reference table at the bottom maps each control to its
`settings.json` key.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Starting: launch (or --minimized)
    Starting --> Guarding: initial scan + promote, monitor armed
    Guarding --> Paused: tray/toolbar "Pause guard"
    Paused --> Guarding: "Resume guard"
    Guarding --> Hidden: window minimized/closed (MinimizeToTray)
    Hidden --> Guarding: tray double-click / "Open"
    Guarding --> [*]: tray menu Exit (or RequestExit)
```

- **Close button ≠ exit.** With *Minimize to tray* on (default), closing hides the
  window; the guard keeps running. A one-time balloon explains this.
- **Second instance** activates the running window and exits (mutex hand-off).
- **Exit** is deliberate: tray menu → *Exit* (stops the guard, removes the icon).

## The window

### Toolbar

| Button | Action |
|---|---|
| **Show all now** | Force-pass: legacy switch + policy cleanup + promote everything |
| **Refresh** | Re-scan registry without writing |
| **Restore defaults** | Confirm dialog → `IsPromoted=0` everywhere, drop legacy override |
| **Restart Explorer** | Confirm dialog → safe shell restart (taskbar flashes ~2 s) |
| **Pause/Resume guard** | Suspend auto-promotion (monitoring continues) |
| Filter box | Live search over name / executable / id |

### Icons tab

Live list of every registered tray icon: visibility checkbox (writes `IsPromoted`
immediately), name, status, executable, last notification time. Hidden-by-exclusion
rows show `Hidden (excluded)`.

### Settings tab

| Control | settings.json key | Default | Notes |
|---|---|---|---|
| Auto-promote hidden icons | `autoPromoteNewIcons` | `true` | the core feature |
| Event-driven monitoring | `useEventDrivenMonitor` | `true` | off → polling |
| Auto-restart Explorer | `autoRestartExplorer` | `false` | 60 s cooldown |
| Balloon on promotion | `showBalloonOnPromote` | `true` | throttled 10 s |
| Poll / re-arm interval (s) | `pollIntervalSeconds` | `3` | 1–3600 |
| Start minimized | `startMinimized` | `true` | |
| Minimize/close hides to tray | `minimizeToTray` | `true` | |
| Start with Windows | `startWithWindows` | `false` | writes Run value `TrayIconGuard` |
| Theme | `theme` | `System` | `System` follows Windows light/dark |
| Exclusions (one per line) | `excludedExecutables` | `[]` | names, paths, `*wildcards*` |

Debounce (`debounceMilliseconds`, default 400) is file-only (edit `settings.json`
directly if you must).

### Activity log tab

In-memory ring (500 entries) of discoveries, promotions, restarts, errors; mirrors
`%LOCALAPPDATA%\TrayIconGuard\logs\TrayIconGuard-<date>.log` (14 files retained).
*Clear view* empties the screen only — the file keeps everything.

## Tray icon menu

| Item | Effect |
|---|---|
| Open TrayIconGuard | show & activate the window |
| Show all icons now | force-pass (same as toolbar) |
| Pause / resume guard | toggle auto-promotion |
| Restart Explorer | confirm → safe restart |
| Exit | stop guard, remove tray icon, shut down |

Double-click opens the window. Balloons announce auto-promotions (throttled).

## Headless one-shots (deployment)

```powershell
TrayIconGuard.exe --promote-all        # promote everything, log, exit (0 ok / 3 partial)
TrayIconGuard.exe --restore-defaults   # give control back to Windows, exit
TrayIconGuard.exe --minimized          # start tray-only
TrayIconGuard.exe --help               # usage dialog
```

No window, no tray icon in one-shot modes — ideal for logon scripts and Intune.

## Settings file

`%APPDATA%\TrayIconGuard\settings.json` — camelCase keys from the table above,
human-editable, atomic writes, corrupt-file recovery (falls back to defaults and
logs a warning). Changes apply on *Save settings* (exclusions/theme) or immediately
for checkboxes.

## Related

- [CLI Reference](CLI-Reference) — flags, exit codes, settings keys in one place
- [How It Works](How-It-Works) — what the guard actually does
- [Troubleshooting](Troubleshooting) — dialogs, DOTNET_ROOT, orphan instances
