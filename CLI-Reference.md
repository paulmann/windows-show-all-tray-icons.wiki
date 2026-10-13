# CLI Reference

Complete parameter/flag reference for all editions, v7.0.3.
Exit codes (every edition): `0` success · `1` error · `2` unsupported platform · `3` partial failure.

## PowerShell module (12 commands)

### Get-TrayIcon
Lists registered icons. `-Name <wildcard>` · `-Promoted <bool?>` · `-ExcludeExecutable <string[]>` · `-AsJson`.
Output: `TrayIconInfo` (Id, DisplayName, ExecutablePath, IconResource, IsPromoted, LastNotification, HasSnapshot, IsExcluded).

### Get-TrayIconState
Health snapshot: counts (total/visible/hidden/excluded), `EnableAutoTray`, `HideSCA*`
policies, autostart command, Windows edition/build, `AllIconsVisible`. `-ExcludeExecutable`, `-AsJson`.

### Enable-AllTrayIcons
| Parameter | Default | Meaning |
|---|---|---|
| `-Components` | `All` | Flags: `PromoteIcons`, `LegacyAutoTray`, `SystemIconPolicies`, `None`, `All` |
| `-ExcludeExecutable` | — | never promote these |
| `-RestartExplorer` | off | apply immediately |
| `-Backup` | off | JSON snapshot first |
| `-Force` | off | no prompts/warnings |
| `-AsJson` | off | JSON summary (pure stdout) |

Summary fields: `TotalIcons, AlreadyVisible, Promoted, Excluded, Failed,
LegacyAutoTraySet, PoliciesCleared, BackupFile, ExplorerRestarted, DurationMs`.

### Disable-AllTrayIcons
`IsPromoted=0` for all + remove `EnableAutoTray`. `-RestartExplorer` · `-KeepLegacySwitch` · `-Force` · `-AsJson`.

### Set-TrayIcon
`-Id <guid>` **or** `-ExecutablePath <wildcard>` (all matches) · `-Promoted $true|$false` · `-RestartExplorer`.

### Backup-TrayIconState / Restore-TrayIconState
- `Backup-TrayIconState [-Path <file>]` → schema v7 JSON (default
  `%LOCALAPPDATA%\ShowAllTrayIcons\backups\TrayIconState-<ts>.json`).
- `Restore-TrayIconState [-Path <file> | -Latest] [-RestartExplorer] [-AsJson]` —
  `ConfirmImpact=High`; recreates subkeys for vanished icons.

### Reset-TrayIconCache
Deletes legacy `TrayNotify\IconStreams|PastIconsStream` + restarts Explorer.
`-SkipExplorerRestart`. No-op with warning when the key is absent (normal on Win11).

### Restart-Explorer
Kill → wait for auto-restart → manual start if needed. `-TimeoutSec 2..30` · `-Force`.

### Start-TrayIconWatcher
| Parameter | Default | Meaning |
|---|---|---|
| `-IntervalSec` | 3 | poll interval / event re-arm window |
| `-DebounceMs` | 400 | settle after notification |
| `-UsePolling` | off | disable event-driven mode |
| `-ExcludeExecutable` | — | never promote |
| `-AutoRestartExplorer` | off | restart after promotions (60 s cooldown) |
| `-TimeoutSec` | 0 | 0 = until Ctrl+C |
| `-OnPromoted` | — | scriptblock per promoted icon |
| `-AsJob` / `-JobName` | off / `TrayIconWatcher` | background thread job |
| `-WhatIf` | — | observe-only mode |

### Install-TrayIconAutostart / Uninstall-TrayIconAutostart
`-Target Gui|Watcher` · `-GuiExecutablePath` · `-StartMinimized` · `-WatcherIntervalSec` ·
`-ExcludeExecutable`. Watcher target stores `pwsh -EncodedCommand` (quoting-immune).
Uninstall removes the Run value `TrayIconGuard` (idempotent).

## Entry scripts (`powershell\`)

| Script | Extra parameters |
|---|---|
| `Enable-AllTrayIcons.ps1` | `-Components`, `-Exclude`, `-RestartExplorer`, `-Backup`, `-Force`, `-AsJson`, `-AndWatch`, `-WatchTimeoutSec`, `-WhatIf/-Confirm` |
| `Disable-AllTrayIcons.ps1` | `-RestartExplorer`, `-FromBackup`, `-BackupPath`, `-Force`, `-AsJson`, `-WhatIf/-Confirm` |
| `Watch-TrayIcons.ps1` | `-IntervalSec`, `-UsePolling`, `-Exclude`, `-AutoRestartExplorer`, `-TimeoutSec`, `-WhatIf/-Confirm` |

Machine-readable contract: with `-AsJson`, stdout contains **only** JSON (announcements
go to the information stream).

## GUI (`TrayIconGuard.exe`)

| Flag | Effect |
|---|---|
| *(none)* | GUI; honors `startMinimized` |
| `--minimized` | start tray-only |
| `--promote-all` | headless promote, exit 0/3 |
| `--restore-defaults` | headless restore, exit 0/3 |
| `--help`, `-h`, `/?` | usage dialog |

Second instance activates the running window, exit 0.

### settings.json keys (`%APPDATA%\TrayIconGuard\settings.json`)
`autoPromoteNewIcons` · `startMinimized` · `minimizeToTray` · `startWithWindows` ·
`autoRestartExplorer` · `showBalloonOnPromote` · `useEventDrivenMonitor` ·
`pollIntervalSeconds` · `debounceMilliseconds` · `theme` (`System|Light|Dark`) ·
`excludedExecutables` (array).

## BAT (`bat\Show-AllTrayIcons.bat`)

`enable | disable | status | backup | restore | watch [N] | restart | help`
plus global `/restart` (or `-restart`) for `enable|disable|restore`. No args → menu.

Launchers: `Run-PowerShell-Edition.bat [enable|disable|watch|help] [args…]` (forwards
≤8 args), `Launch-TrayIconGuard.bat [exe-args…]`.

## build.ps1 tasks

`Clean · Analyze · Test · Verify · BuildExe · PublishExe · Package · All` with
`-Configuration Debug|Release`, `-Runtime win-x64|win-arm64`, `-FrameworkDependent`
(opt out of the self-contained default), `-SkipTests`.

## Related

- [PowerShell Guide](PowerShell-Guide) · [GUI Guide](GUI-Guide) · [BAT Guide](BAT-Guide)
- [Deployment & Automation](Deployment-and-Automation) — using these contracts at scale
