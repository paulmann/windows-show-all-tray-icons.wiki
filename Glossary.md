# Glossary

| Term | Meaning in this project |
|---|---|
| **Notification area / system tray** | The taskbar region right of the clock holding app icons and the overflow chevron. |
| **Overflow flyout** | The `^` popup holding icons Windows chose to hide. |
| **`NotifyIconSettings`** | `HKCU\Control Panel\NotifyIconSettings` — per-icon registration store (Win10 1703+). The single source of truth v7 writes. |
| **`IsPromoted`** | DWORD in each `NotifyIconSettings` subkey: `1` visible on taskbar, `0` hidden in overflow. What the Settings toggle and this tool write. |
| **Icon id** | Subkey name (usually a GUID) identifying one icon registration. |
| **Decay** | The process by which one-shot visibility fixes get overwritten when apps re-register icons. The raison d'être of the watcher. |
| **Watcher / guard** | Component monitoring `NotifyIconSettings` (event-driven or polling) and re-promoting hidden icons. |
| **Debounce** | ~400 ms quiet period after a registry notification before scanning, collapsing write bursts. |
| **Heartbeat scan** | Periodic consistency scan when no notification fired (event-mode re-arm timeout). |
| **Exclusions** | User-defined apps (name/path/`*wildcard*`) the guard never promotes. |
| **`EnableAutoTray`** | Legacy `HKCU\...\CurrentVersion\Explorer` DWORD (XP–Win7 "hide inactive icons"); kept only as belt-and-suspenders. |
| **`HideSCA*`** | Policy values (`HideSCAVolume/Network/Power`) under `...\Policies\Explorer` that force-hide system icons; v7 removes stale `=1` entries. |
| **`TrayNotify` cache** | Pre-1703 binary caches (`IconStreams`, `PastIconsStream`); repair-only target via `Reset-TrayIconCache`. |
| **Safe Explorer restart** | Kill all `explorer.exe` → wait for auto-restart → start manually if absent. Taskbar flashes ~2 s. |
| **apphost** | The native `TrayIconGuard.exe` stub that locates a .NET runtime before managed code runs; source of the "install .NET" dialog. |
| **Framework-dependent vs self-contained** | EXE needing an installed Desktop Runtime vs EXE carrying its own (~148 MB). v7.3 publishes self-contained by default. |
| **`DOTNET_ROOT`** | Env var overriding apphost runtime probing; ambient poisoned values cause false "install .NET" dialogs. |
| **Single-file publish** | .NET publish mode bundling assemblies into one EXE (`PublishSingleFile`). |
| **Exit codes** | `0` ok · `1` error · `2` unsupported platform · `3` partial failure — uniform across editions. |
| **Pure-stdout contract** | With `-AsJson`, stdout carries only JSON; announcements use the information stream. |
| **Machine-readable mode** | Code paths activated by `-AsJson` (PS) / headless flags (GUI). |
| **Run value `TrayIconGuard`** | The single HKCU Run-key entry all editions share for autostart. |
| **Phoenix** | Codename of the v7 rewrite (superseding 4.x/6.x upstream code). |
| **Audit round** | External on-Windows verification pass with measured defect reports (three so far). |
| **RAGRAF** | The audit agent's code-index corpus; its directories are git-ignored (`.ragraf/`). |

## Related

- [How It Works](How-It-Works) · [CLI Reference](CLI-Reference) · [Architecture](Architecture)
