# Installation

Three editions, three installation stories. Nothing here requires administrator
rights; everything is per-user (`HKCU`, `%LOCALAPPDATA%`, `%APPDATA%`).

## Requirements recap

| Component | Requirement |
|---|---|
| OS | Windows 10 1703+ (15063+), Windows 11, Server 2019/2022/2025 |
| GUI (self-contained EXE) | none — runtime is embedded |
| GUI (framework-dependent EXE) | .NET 10 **Desktop Runtime** (not the SDK) |
| PowerShell edition | PowerShell 7.6+ LTS (`winget install --id Microsoft.PowerShell`) |
| BAT edition | none |

> [!WARNING]
> If a framework-dependent EXE claims ".NET must be installed" although the runtime
> exists, an ambient `DOTNET_ROOT` is probably masking it (dev shells export it to a
> bundled .NET 8). See [Troubleshooting](Troubleshooting#gui-demands-net-must-be-installed-although-net-10-is-installed).
> The self-contained release (default since v7.0.3) is immune.

## GUI edition

### Option 1 — Installer (recommended for end users)

1. Compile `installer\TrayIconGuard.iss` with Inno Setup 6 (or take a prebuilt
   `TrayIconGuard-7.0.3-setup.exe` from Releases).
2. Run it: per-user install to `%LOCALAPPDATA%\Programs\TrayIconGuard`, no UAC.
   Tasks offered: *start at sign-in* (recommended), *show all icons now*, desktop icon.
3. The wizard launches the app minimized; it promotes everything on first start.

### Option 2 — Portable

1. `pwsh -NoProfile -File build.ps1 -Task PublishExe` (or unpack the dist ZIP).
2. Put the folder anywhere; run `TrayIconGuard.exe` (add `--minimized` for tray-only).
3. Optional autostart: GUI Settings → *Start with Windows*, or
   `Install-TrayIconAutostart -Target Gui -StartMinimized`.

### Option 3 — From source in VS Code

Open the repo, `Ctrl+Shift+B` builds, `F5` runs. Details:
[Build from Source](Build-from-Source).

## PowerShell edition

No gallery publish — install by folder (keeps the supply chain trivial):

```powershell
# 1. place the repo (or just powershell\) anywhere, e.g.:
Copy-Item -Recurse .\powershell "$env:LOCALAPPDATA\ShowAllTrayIcons"

# 2. import by full path (profile line optional):
Import-Module "$env:LOCALAPPDATA\ShowAllTrayIcons\modules\ShowAllTrayIcons\ShowAllTrayIcons.psd1"

# 3. optional: expose on $env:PSModulePath instead
$env:PSModulePath += ";$env:LOCALAPPDATA\ShowAllTrayIcons\modules"
```

Verify: `Get-Command -Module ShowAllTrayIcons` → 12 commands.

## BAT edition

Copy `bat\` anywhere (or run from the repo). No installation at all:

```bat
bat\Show-AllTrayIcons.bat enable
```

## Autostart (any edition)

```powershell
Install-TrayIconAutostart -Target Gui -StartMinimized      # GUI at logon
Install-TrayIconAutostart -Target Watcher                  # headless PS watcher at logon
Uninstall-TrayIconAutostart                                # remove
```

GUI: Settings → *Start with Windows*. Installer: task checkbox. All write the same
Run value `TrayIconGuard`.

## Uninstall

1. Remove autostart (above) or GUI Settings → untick *Start with Windows*.
2. Restore defaults if desired: `Disable-AllTrayIcons`, `TrayIconGuard.exe --restore-defaults`,
   or `Restore-TrayIconState -Latest` from your backup.
3. Delete the install folder and (optionally) the data dirs:
   `%APPDATA%\TrayIconGuard`, `%LOCALAPPDATA%\TrayIconGuard`,
   `%LOCALAPPDATA%\ShowAllTrayIcons`.
4. Installer build: use *Apps & features → TrayIconGuard → Uninstall* (also kills a
   running guard and removes the Run value).

## Legacy files note

The repository root still contains the pre-7.0 artifacts
(`Enable-AllTrayIcons.bat`, `Enable-AllTrayIcons.ps1`, `*.reg`) **frozen and
deprecated** for URL compatibility. Do not install from them; see `LEGACY-NOTICE.md`
in the repo and [Release History](Release-History).

## Related

- [Deployment & Automation](Deployment-and-Automation) — fleets, Intune/SCCM/GPO
- [Quick Start](Quick-Start) — first run per edition
- [Troubleshooting](Troubleshooting) — when install or first start misbehaves
