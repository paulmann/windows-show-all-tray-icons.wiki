# Deployment & Automation

Everything an IT pro needs: unattended modes, contracts, fleet patterns, signing.

## Contracts you can rely on

- **Exit codes** (all editions): `0` ok · `1` error · `2` unsupported platform/pwsh
  missing · `3` partial failure.
- **JSON output**: `-AsJson` (PS wrappers & module) writes *only* JSON to stdout —
  safe to pipe even with `-WhatIf`.
- **Idempotence**: `enable` twice = second run reports `Promoted 0`; watchers are
  single-flight; autostart install is idempotent.
- **Per-user scope**: HKCU only; run in the *user* context (logon script, user
  scheduled task, Intune user-context PowerShell). There is deliberately **no
  machine-wide mode** — per-icon visibility is a per-user Windows concept.

## Headless one-shots

```powershell
# GUI bits, no window:
TrayIconGuard.exe --promote-all          # exit 0 / 3; logs to %LOCALAPPDATA%\TrayIconGuard\logs
TrayIconGuard.exe --restore-defaults

# PowerShell bits:
.\powershell\Enable-AllTrayIcons.ps1 -Force -Backup -AsJson | Out-File result.json
.\powershell\Disable-AllTrayIcons.ps1 -FromBackup -Force

# BAT bits:
bat\Show-AllTrayIcons.bat enable /restart
```

## Persistent protection patterns

| Pattern | Command / config | Notes |
|---|---|---|
| GUI at logon | `Install-TrayIconAutostart -Target Gui -StartMinimized` or installer task | Run value `TrayIconGuard` |
| Headless watcher at logon | `Install-TrayIconAutostart -Target Watcher` | `-EncodedCommand`, no console |
| PS job in a profile | `Start-TrayIconWatcher -AsJob` | session-scoped |
| Scheduled task (user) | action `pwsh.exe -NoProfile -File Watch-TrayIcons.ps1` | trigger: at logon |
| BAT poll guard | `Show-AllTrayIcons.bat watch 5` via task/logon | no runtimes at all |

## Intune / SCCM / GPO sketches

<details>
<summary>Intune (PowerShell, user context)</summary>

```powershell
# detection: Run value exists AND module present
$run = (Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -Name TrayIconGuard -EA SilentlyContinue)
if (-not $run) { exit 1 }
# install: copy repo payload to %LOCALAPPDATA%\ShowAllTrayIcons, then:
& "$env:LOCALAPPDATA\ShowAllTrayIcons\powershell\Enable-AllTrayIcons.ps1" -Force -Backup
Install-TrayIconAutostart -Target Watcher
exit 0
```
</details>

<details>
<summary>GPO logon script (BAT-only environments)</summary>

```bat
\\contoso.com\sysvol\...\Show-AllTrayIcons.bat enable
```
Pair with a second logon entry `... watch 5` in a hidden window if guarding is
required without runtimes.
</details>

<details>
<summary>Monitoring probe</summary>

```powershell
$s = Get-TrayIconState
if (-not $s.PlatformSupported) { exit 2 }
if (-not $s.AllIconsVisible)   { exit 3 }
exit 0
```
</details>

## Signing (production)

Unsigned EXEs trigger SmartScreen. Sign before fleet rollout:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /a TrayIconGuard.exe
signtool verify /pa /v TrayIconGuard.exe
```

PowerShell edition: `Set-AuthenticodeSignature` on entry scripts + module files, or
distribute via a trusted repository with `AllSigned`. CI intentionally does not sign
(secrets belong in your release pipeline).

## What deployment must NOT do

- Run as SYSTEM/admin for HKCU writes (it will edit the wrong hive).
- Delete `NotifyIconSettings` wholesale (that wipes user icon history; promote instead).
- Ship the frozen legacy files from the repo root (see `LEGACY-NOTICE.md`).

## Related

- [Installation](Installation) — per-machine steps
- [CLI Reference](CLI-Reference) — flags and exit codes
- [Security & Privacy](Security-and-Privacy) — scope statement for reviewers
