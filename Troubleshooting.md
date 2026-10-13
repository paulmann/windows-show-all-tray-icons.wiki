# Troubleshooting

Symptom → cause → fix. Exit codes and log locations first, because everything else
refers to them.

## Quick facts

- Exit codes: `0` ok · `1` error · `2` unsupported platform/pwsh missing · `3` partial.
- Logs: GUI `%LOCALAPPDATA%\TrayIconGuard\logs\` · PS `%LOCALAPPDATA%\ShowAllTrayIcons\logs\` ·
  BAT `%LOCALAPPDATA%\ShowAllTrayIcons\logs\bat.log`.
- Everything is per-user (HKCU). No admin rights involved, ever.

## Symptoms

### Icons hidden again hours/days after a fix
Explorer resets `IsPromoted` when apps re-register (updates/crashes/reboots) — the
decay problem. Run a guard: GUI (default), `Start-TrayIconWatcher -AsJob`, or
`Show-AllTrayIcons.bat watch`. Enable autostart so it survives reboots.

### Changes apply only after Explorer restart
Most systems apply live; some Windows 11 24H2+ builds and fast-user-switching
sessions cache the layout. Use `-RestartExplorer` / toolbar button / `enable /restart`.

### Taskbar did not come back after a restart
Run `Restart-Explorer` again (it starts the shell manually if auto-restart failed),
or Task Manager → *Run new task* → `explorer.exe`.

### GUI demands ".NET must be installed" although .NET 10 IS installed
The apphost resolves runtimes via `DOTNET_ROOT` **first** when set. Dev shells and
bundled toolchains export it pointing at an embedded .NET 8 without
`Microsoft.WindowsDesktop.App` — the real install in `C:\Program Files\dotnet` is
then never probed.

```bat
echo %DOTNET_ROOT%
dotnet --list-runtimes
```

Fixes: use the **self-contained** build (default since v7.0.3); or
`set "DOTNET_ROOT="` before launch (`Launch-TrayIconGuard.bat` already does); or
point it correctly: `set "DOTNET_ROOT=C:\Program Files\dotnet"`.
And remember: the app needs the Desktop **Runtime**, never the SDK.

### "PowerShell 7.6+ required" from the scripts
Install `winget install --id Microsoft.PowerShell`. Windows PowerShell 5.1 is
unsupported by design in v7.

### BAT: "Windows build … is too old"
`NotifyIconSettings` requires 1703+. Older systems have no supported store; the tool
refuses instead of corrupting legacy caches.

### SmartScreen warning on TrayIconGuard.exe
Open-source builds are unsigned. *More info → Run anyway*, or sign your own build
([Deployment](Deployment-and-Automation#signing-production)).

### Phantom icons of uninstalled apps
`Reset-TrayIconCache` (PS). On Windows 11 entries usually clear on their own; a stale
subkey can be removed manually: `Get-TrayIcon -Name '*oldapp*'` → note `Id` →
`Remove-Item "HKCU:\Control Panel\NotifyIconSettings\<Id>" -Recurse`.

### `Get-TrayIcon` returns nothing
No icon registrations for this user yet (fresh profile / server session). The store
fills as apps start; watchers pick them up.

### GUI: "another instance is running" but no window
It is tray-minimized — click the `^` chevron and double-click the icon. Orphaned?
`Stop-Process -Name TrayIconGuard -Force`.

### Watcher promotes an app I want hidden
Add an exclusion: GUI Settings → Exclusions, `-ExcludeExecutable onedrive.exe`, or
exclusions in `Install-TrayIconAutostart -Target Watcher`. Then hide it once with
`Set-TrayIcon -Promoted $false` — the guard will respect the exclusion.

### Counts differ between BAT and PowerShell
They should not (fixed in v7.0.1, regression-tested). If they do, you are running a
pre-7.0.1 BAT — check `Show-AllTrayIcons.bat help` header version.

## FAQ

**Does it hide the overflow chevron itself?** No — Windows 11 has no supported switch
for that. The flyout simply stays empty because everything is promoted.

**Too many icons on a small screen?** Use exclusions; promoted icons that don't fit
are clipped by Windows itself.

**Multi-user / RDP / kiosk?** Per-user by design; deploy per user context
([Deployment](Deployment-and-Automation)). No machine-wide mode exists on purpose.

**Is there telemetry or phone-home?** None. No network activity at runtime at all
([Security & Privacy](Security-and-Privacy)).

**Can I trust `-WhatIf`?** Yes: it is honored everywhere, including the watcher
(observe-only mode) and machine-readable paths (pure JSON, no writes).

## Getting help

Open an issue with: `winver` build, edition + version (`TrayIconGuard.exe` file
version / module `ModuleVersion`), relevant log tail, and
`Get-TrayIconState | ConvertTo-Json` output.

## Related

- [Installation](Installation) · [GUI Guide](GUI-Guide) · [BAT Guide](BAT-Guide)
- [Independent Audits](Independent-Audits) — why these behaviors are the fixed ones
