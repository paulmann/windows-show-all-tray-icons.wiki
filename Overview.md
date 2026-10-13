# Overview

**Show All Tray Icons** is a Windows utility suite that makes every notification-area
icon permanently visible — and, uniquely, *keeps* it that way against Windows' own
habit of re-hiding icons. It ships as three independent editions that share one
behavior contract.

## Who is this for

| Audience | Typical use | Best edition |
|---|---|---|
| End users annoyed by the overflow chevron `^` | Set-and-forget tray guard | [GUI](GUI-Guide) |
| Power users & scripters | Per-icon control, backups, watcher jobs | [PowerShell](PowerShell-Guide) |
| Locked-down PCs / quick fixes | No runtime, no installs, menu-driven | [BAT](BAT-Guide) |
| IT pros (Intune/SCCM/GPO) | Unattended deploy, exit codes, JSON output | [Deployment](Deployment-and-Automation) |
| Developers & contributors | Module internals, WPF app, tests, CI | [Architecture](Architecture) |

## Feature map

- **Promote everything** — sets `IsPromoted=1` for every registered tray icon
  (the same store the Windows Settings toggle uses per icon).
- **The guard (watcher)** — event-driven registry monitoring
  (`RegNotifyChangeKeyValue`) with debounce; re-promotes icons Windows hides when
  apps start, update, crash or re-register. Available in all three editions
  (GUI built-in, `Start-TrayIconWatcher`, BAT `watch` loop).
- **Per-icon control** — show/hide individual apps by executable wildcard or registry id;
  **exclusions** for apps you *want* hidden.
- **State management** — JSON backup/restore of the full tray state; legacy cache
  reset for phantom icons; safe Explorer restart.
- **Autostart** — HKCU Run key management for GUI or headless watcher.
- **Ops-grade I/O** — stable exit codes (`0/1/2/3`), `-AsJson` machine output with a
  *pure-stdout contract*, `-WhatIf/-Confirm` everywhere, rotating file logs.
- **GUI polish** — tray-resident window, dark/light themes following Windows,
  balloon notifications on auto-promotion, activity log, single instance,
  PerMonitorV2 DPI, headless one-shot modes for deployment.

## Editions at a glance

| | GUI `TrayIconGuard.exe` | PowerShell module | BAT |
|---|---|---|---|
| Dependencies | none (self-contained) or .NET 10 Desktop Runtime (framework-dependent) | PowerShell 7.6+ | none (`reg.exe` only) |
| Watcher | built-in, event-driven | `Start-TrayIconWatcher` (`-AsJob`) | polling loop (`watch N`) |
| Per-icon UI | yes (list + toggles) | `Set-TrayIcon` | no |
| Backup/restore | via module/CLI | JSON schema v7 | `.reg` export/import |
| Unattended mode | `--promote-all`, `--restore-defaults` | `-AsJson -Force` | args + exit codes |
| Best for | daily driving | automation, fleets | emergencies, minimal PCs |

Full comparison and decision guide: [Editions](Editions).

## System requirements

- **OS:** Windows 10 1703 (build 15063) or newer, Windows 11, Windows Server 2019/2022/2025.
  The `NotifyIconSettings` store does not exist on older builds; the tools refuse to run
  rather than corrupt legacy caches.
- **Rights:** standard user. Everything lives in `HKCU` — no admin, no UAC, ever.
- **GUI:** self-contained release EXE needs nothing; framework-dependent build needs
  the .NET 10 **Desktop Runtime** (not the SDK). See [Installation](Installation).
- **PowerShell edition:** PowerShell **7.6+ LTS** (Core). Windows PowerShell 5.1 is
  intentionally unsupported.
- **BAT edition:** stock Windows only.

## Where things live on disk

| Data | Location |
|---|---|
| GUI settings | `%APPDATA%\TrayIconGuard\settings.json` |
| GUI logs (14 days) | `%LOCALAPPDATA%\TrayIconGuard\logs\TrayIconGuard-<date>.log` |
| PS module logs | `%LOCALAPPDATA%\ShowAllTrayIcons\logs\` |
| PS JSON backups | `%LOCALAPPDATA%\ShowAllTrayIcons\backups\TrayIconState-*.json` |
| BAT backup | `%LOCALAPPDATA%\ShowAllTrayIcons\backups\TrayIconsBackup.reg` (+ `-prev`) |

## Related

- [The Problem](The-Problem) — why this tool needs to exist
- [How It Works](How-It-Works) — registry mechanics and the watcher
- [Quick Start](Quick-Start) — three commands to visible icons
