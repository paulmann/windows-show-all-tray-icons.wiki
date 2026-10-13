# PowerShell Guide: ShowAllTrayIcons module

PowerShell 7.6+ (LTS), Windows only. Import:

```powershell
Import-Module <repo>\powershell\modules\ShowAllTrayIcons\ShowAllTrayIcons.psd1
```

Twelve commands, grouped by intent below. Every state-changing command supports
`-WhatIf` / `-Confirm`; summary-returning commands support `-AsJson` with a
**pure-stdout contract** (under `-WhatIf` the announcement goes to the information
stream, so `... -AsJson -WhatIf | ConvertFrom-Json` parses cleanly).

## Inspect

```powershell
Get-TrayIcon                                  # everything registered
Get-TrayIcon -Promoted $false                 # hidden right now
Get-TrayIcon -Name '*discord*'                # wildcard over name/id/exe
Get-TrayIcon -AsJson                          # machine-readable

Get-TrayIconState                             # health snapshot (monitoring probe)
(Get-TrayIconState).AllIconsVisible           # accounts for exclusions
```

## Change

```powershell
Enable-AllTrayIcons -Backup -RestartExplorer  # promote all + legacy + policies, safely
Enable-AllTrayIcons -Components PromoteIcons  # only the primary mechanism
Enable-AllTrayIcons -ExcludeExecutable onedrive.exe, '*teams*'

Set-TrayIcon -ExecutablePath 'discord*' -Promoted $true      # per-icon show
Set-TrayIcon -Id '{B15FA34F-...}' -Promoted $false           # per-icon hide

Disable-AllTrayIcons                            # back to Windows-managed hiding
Reset-TrayIconCache                             # phantom icons repair (legacy cache)
Restart-Explorer -Force                         # safe shell restart
```

## Protect over time

```powershell
Start-TrayIconWatcher                            # foreground guard (Ctrl+C stops)
Start-TrayIconWatcher -AsJob                     # background thread job
Start-TrayIconWatcher -ExcludeExecutable onedrive.exe -AutoRestartExplorer
Start-TrayIconWatcher -WhatIf                    # observe-only: report, change nothing
Receive-Job -Name TrayIconWatcher -Keep          # watch its stream output

Install-TrayIconAutostart -Target Gui -StartMinimized   # logon: GUI
Install-TrayIconAutostart -Target Watcher               # logon: headless watcher
Uninstall-TrayIconAutostart
```

> [!TIP]
> `-OnPromoted { param($i) ... }` gives you a callback per auto-promoted icon —
> perfect for custom notifications or ticketing hooks.

## State management

```powershell
Backup-TrayIconState                                  # JSON schema v7 snapshot
Backup-TrayIconState -Path .\before-upgrade.json
Restore-TrayIconState -Latest -RestartExplorer        # newest backup
Restore-TrayIconState -Path .\before-upgrade.json     # explicit file
```

Backups capture per-icon `IsPromoted`/paths plus legacy values — restore recreates
subkeys for icons that unregistered meanwhile.

## Entry scripts (console UX + exit codes)

```powershell
.\powershell\Enable-AllTrayIcons.ps1  -Backup -RestartExplorer -Force
.\powershell\Enable-AllTrayIcons.ps1  -AsJson -Exclude onedrive.exe
.\powershell\Enable-AllTrayIcons.ps1  -AndWatch          # enable, then guard foreground
.\powershell\Disable-AllTrayIcons.ps1 -FromBackup -Force # rollback via newest backup
.\powershell\Watch-TrayIcons.ps1 -TimeoutSec 3600
```

Exit codes: `0` ok · `1` error · `2` unsupported platform · `3` partial failure —
safe for Task Scheduler/CI assertions.

## Recipes

<details>
<summary>Logon-script deployment (per user)</summary>

```powershell
& "$env:LOCALAPPDATA\ShowAllTrayIcons\..\Enable-AllTrayIcons.ps1" -Force -Backup
Install-TrayIconAutostart -Target Watcher
```
</details>

<details>
<summary>Monitoring probe (scheduled task / Zabbix / Prometheus exporter)</summary>

```powershell
$s = Get-TrayIconState -AsJson | ConvertFrom-Json
if (-not $s.AllIconsVisible) { exit 3 }   # alert condition
exit 0
```
</details>

<details>
<summary>Audit what changed last night</summary>

```powershell
Get-Content "$env:LOCALAPPDATA\ShowAllTrayIcons\logs\ShowAllTrayIcons-$(Get-Date -f yyyyMMdd).log" |
    Select-String 'Promoted|discovered'
```
</details>

## Related

- [CLI Reference](CLI-Reference) — every parameter, all editions
- [Deployment & Automation](Deployment-and-Automation) — fleets and JSON contracts
- [Architecture](Architecture) — module internals (loader, classes, private core)
