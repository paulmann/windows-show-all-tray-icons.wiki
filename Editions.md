# Editions: GUI, PowerShell, BAT

All three editions implement the same contract: identical registry mechanics, exit
codes (`0/1/2/3`), data locations and autostart value. They differ in interaction
style and dependencies — pick by scenario, mix freely on one machine.

## Decision guide

```mermaid
flowchart TD
    Q1{Do you want a<br/>set-and-forget tray app?}
    Q1 -- yes --> GUI[GUI edition<br/>TrayIconGuard.exe]
    Q1 -- no --> Q2{Automating or<br/>scripting it?}
    Q2 -- yes --> Q3{Is PowerShell 7.6+<br/>available?}
    Q3 -- yes --> PS[PowerShell edition<br/>ShowAllTrayIcons module]
    Q3 -- no --> BAT1[BAT edition]
    Q2 -- no --> Q4{Locked-down or<br/>minimal machine?}
    Q4 -- yes --> BAT2[BAT edition]
    Q4 -- no --> GUI2[GUI edition]
```

## GUI — `TrayIconGuard.exe`

WPF application on .NET 10, **zero NuGet dependencies**, tray-resident.

- Lives in the notification area; minimize/close hide instead of quit (configurable).
- Event-driven guard always on (pausable); balloon when an icon is auto-promoted.
- Icons tab: live list with per-icon visibility toggles, search filter, last-seen.
- Settings tab: auto-promote, auto-restart Explorer (60 s cooldown), event-driven vs
  polling, poll interval, balloons, theme (system/light/dark), start-with-Windows,
  start minimized, exclusions editor.
- Activity log tab mirrors the file log (`%LOCALAPPDATA%\TrayIconGuard\logs`).
- Headless one-shots for deployment: `--promote-all`, `--restore-defaults`,
  `--minimized`, `--help`.
- Single instance (second launch activates the running window).
- Release publish is **self-contained** by default: no .NET installation needed at all.

Details: [GUI Guide](GUI-Guide).

## PowerShell — module `ShowAllTrayIcons` (pwsh 7.6+)

Twelve exported commands with full help, `-WhatIf/-Confirm`, JSON output:

`Get-TrayIcon`, `Get-TrayIconState`, `Enable-AllTrayIcons`, `Disable-AllTrayIcons`,
`Set-TrayIcon`, `Backup-TrayIconState`, `Restore-TrayIconState`, `Reset-TrayIconCache`,
`Restart-Explorer`, `Start-TrayIconWatcher`, `Install-TrayIconAutostart`,
`Uninstall-TrayIconAutostart`.

Plus thin entry scripts (`Enable-AllTrayIcons.ps1`, `Disable-AllTrayIcons.ps1`,
`Watch-TrayIcons.ps1`) with colored console UX and stable exit codes for task
schedulers. Ideal for Intune/SCCM/GPO logon scripts and monitoring integration
(`Get-TrayIconState` is a health probe).

Details: [PowerShell Guide](PowerShell-Guide) · [CLI Reference](CLI-Reference).

## BAT — `Show-AllTrayIcons.bat`

Dependency-free (only `reg.exe`, `taskkill`, `timeout`): interactive menu plus
`enable | disable | status | backup | restore | watch N | restart | help`,
`/restart` flag, logging, build-gate (refuses pre-1703 Windows), exit codes.
The `watch` loop is a polling guard for machines where nothing else may run.
Two launchers ship alongside: `Run-PowerShell-Edition.bat` (pwsh bridge) and
`Launch-TrayIconGuard.bat` (finds the GUI EXE in install/build/publish locations).

Details: [BAT Guide](BAT-Guide).

## Mixing editions safely

- All editions share the HKCU Run value `TrayIconGuard`; installing autostart from one
  replaces the other's command — expected, not a conflict.
- Running the GUI while a PS watcher job runs is redundant but harmless (scans are
  idempotent; promotions are write-once per hidden icon).
- Backups are cross-edition readable: JSON (PS/GUI via module) and `.reg` (BAT).

## Related

- [Installation](Installation) — getting each edition onto a machine
- [Quick Start](Quick-Start) — first five minutes per edition
