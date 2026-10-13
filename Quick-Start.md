# Quick Start

Five minutes from zero to permanently visible tray icons. Pick your edition; every
path is reversible ([restore defaults](#undoing-everything)).

## GUI (recommended)

1. Run `TrayIconGuard.exe` (installer, portable folder, or Releases ZIP).
2. It starts minimized in the notification area and promotes every hidden icon
   immediately. A balloon appears when it re-promotes something later.
3. Done. It now guards forever; enable *Start with Windows* in Settings to survive
   reboots (the installer offers this as a task).

<details>
<summary>First-run checklist (optional)</summary>

- Double-click the tray icon → **Icons** tab: everything shows `Visible`.
- **Settings** tab: tick *Start with Windows*; add exclusions for apps you want hidden.
- **Activity log** tab: watch discoveries/promotions in real time.
</details>

## PowerShell

```powershell
cd <repo>
.\powershell\Enable-AllTrayIcons.ps1 -Backup -RestartExplorer -Force   # one-shot, with safety net

# keep it permanent (background guard as a thread job):
Import-Module .\powershell\modules\ShowAllTrayIcons
Start-TrayIconWatcher -AsJob

# ...or at every logon instead:
Install-TrayIconAutostart -Target Watcher
```

Verify any time: `Get-TrayIconState` (counts, legacy switches, autostart) or
`Get-TrayIcon -Promoted $false` (what is hidden right now).

## BAT

```bat
bat\Show-AllTrayIcons.bat enable          :: promote everything now
bat\Show-AllTrayIcons.bat watch 5         :: keep guarding (poll every 5 s), Ctrl+C stops
```

No arguments? You get an interactive menu.

## Undoing everything

| Edition | Command |
|---|---|
| GUI | tray menu → *Exit*; Settings → untick autostart; `TrayIconGuard.exe --restore-defaults` |
| PowerShell | `.\powershell\Disable-AllTrayIcons.ps1` or `Restore-TrayIconState -Latest` |
| BAT | `bat\Show-AllTrayIcons.bat disable` or `restore` |

## Related

- [Installation](Installation) — installers, autostart, uninstall
- [Editions](Editions) — choosing between GUI/PS/BAT
- [Troubleshooting](Troubleshooting) — icons hidden again? watcher not running?
