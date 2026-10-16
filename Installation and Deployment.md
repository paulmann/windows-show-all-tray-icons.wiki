# Installation and Deployment

Four supported ways to get TrayIconGuard onto a machine — embedded wizard, script
installer, optional Inno package, MSIX/Store kit — plus the headless deployment patterns
and the SmartScreen/Mark-of-the-Web reality of an unsigned community binary. Everything is
per-user: no UAC prompts, no machine-wide state.

---

## Contents

- [Option 1: embedded wizard (recommended)](#option-1-embedded-wizard-recommended)
- [Option 2: script installer](#option-2-script-installer)
- [Option 3: Inno Setup package](#option-3-inno-setup-package)
- [Option 4: MSIX / Microsoft Store kit](#option-4-msix--microsoft-store-kit)
- [Portable mode](#portable-mode)
- [Autostart](#autostart)
- [Headless deployment](#headless-deployment)
- [SmartScreen, MOTW and signing](#smartscreen-motw-and-signing)
- [Uninstall, cleanly](#uninstall-cleanly)
- [See also](#see-also)

---

## Option 1: embedded wizard (recommended)

Run the downloaded executable once. While the install mode is unknown, the first-run
wizard offers:

| Choice | Effect |
|---|---|
| Install folder | default `%LOCALAPPDATA%\Programs\TrayIconGuard`; folder picker via `IFileOpenDialog` (`FOS_PICKFOLDERS`) |
| Start with Windows | HKCU Run entry `"…\TrayIconGuard.exe" --minimized` |
| Desktop shortcut | `TrayIconGuard.lnk` on the desktop |
| Start Menu shortcut | `TrayIconGuard.lnk` plus `Uninstall TrayIconGuard.lnk` (`--uninstall`) in the Programs group |
| **Install** | copies the exe (MOTW-free copy), writes shortcuts + Apps & Features entry (`HKCU\…\Uninstall\TrayIconGuard`), relaunches from the install folder |
| **Just run once, no install** | portable mode; recorded as `install.mode = "portable"` |

Implementation: `src/core/installer.cpp`, `src/ui/setupwizard.cpp`. The Apps & Features
entry points its uninstall string at `"<exe>" --uninstall`.

> [!NOTE]
> The copy step uses `CopyFileW`, which does **not** carry the Zone.Identifier alternate
> data stream: an installed copy is Mark-of-the-Web free, so later launches and logon
> autostart run without SmartScreen prompts. This is the repository's recommended
> SmartScreen mitigation (`docs/SMARTSCREEN.md`).

## Option 2: script installer

```powershell
powershell -ExecutionPolicy Bypass -File installer\install.ps1            # copy + Start Menu + Apps&Features
powershell -ExecutionPolicy Bypass -File installer\install.ps1 -Autostart # ... plus HKCU Run entry
installer\install.bat                                                     # CMD launcher for the same script
```

`install.ps1` copies `dist\TrayIconGuard.exe` (or an exe placed next to `installer/`) to
`%LOCALAPPDATA%\Programs\TrayIconGuard`, creates the Start Menu group and the uninstall
registry entry whose uninstall string runs the copied `uninstall.ps1`. Note for
maintainers: the script's `$version` literal is one of the stale 8.0.0 strings catalogued
in [[Changelog and Versioning]]; it affects only the displayed Apps & Features version.

## Option 3: Inno Setup package

`installer/TrayIconGuard.iss` builds a classical `setup.exe` for environments that require
one (SCCM/Intune win32 apps, offline media). It installs to
`{localappdata}\Programs\TrayIconGuard` with `PrivilegesRequired=lowest` and x64-only
architecture flags. The application itself needs no installer; this is packaging
convenience only.

## Option 4: MSIX / Microsoft Store kit

`store/` contains a Desktop Bridge manifest (`runFullTrust`), 37 logo/splash assets and
`make_msix.ps1` (needs only the SDK's `makeappx.exe`). Store-specific behaviors documented
in `docs/STORE.md`:

- packaged fullTrust apps keep real HKCU access, so the guard works unchanged;
- `%APPDATA%` writes redirect to the package-private store — settings/logs/snapshots live
  inside the package's private folders;
- the `windows.startupTask` extension is present but disabled by default and is the
  preferred autostart for packaged builds over the HKCU Run key;
- Partner Center signs Store submissions, which also removes SmartScreen friction.

## Portable mode

One executable, anywhere. Settings/logs/snapshots still live in the profile folders. If
the file arrived from the internet, unblock it once (`Unblock-File`) or accept a single
SmartScreen prompt; autostart from a blocked location re-triggers the prompt at logon.

## Autostart

| Method | Command / location |
|---|---|
| CLI | `TrayIconGuard.exe --install-autostart` / `--uninstall-autostart` |
| GUI | Dashboard hint card, or the wizard's *Start with Windows* |
| Registry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\TrayIconGuard = "<exe>" --minimized` |
| Packaged | Settings → Apps → Startup (startupTask) |

The GUI reconciles `behavior.autoStart` against the registry at launch: enabling the
setting installs the value, disabling removes it.

## Headless deployment

```powershell
# persistent watcher without GUI, started at logon
schtasks /Create /TN TrayGuard /TR "C:\Tools\TrayIconGuard.exe --watch" /SC ONLOGON

# one-shot reconcile in an existing logon script
C:\Tools\TrayIconGuard.exe --promote-all

# monitoring endpoint
C:\Tools\TrayIconGuard.exe --status --json
```

For published 8.3.0/8.4.0 builds, pre-seed `settings.json` with
`"guard": { "pollMs": 5000 }` so the headless loop reconciles on a timer (see
[[The Guard Watcher]]); the patched build restores true event-driven wakeups.

## SmartScreen, MOTW and signing

The binary is **not code-signed**. First launch of a downloaded copy shows SmartScreen;
the repository's guidance, in order of preference: install via the wizard (MOTW-free
copy), unblock the portable copy, or sign it yourself:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.sectigo.com /td SHA256 /f cert.pfx /p <pwd> dist\TrayIconGuard.exe
```

Signing changes the bytes, so re-hash and republish the feed afterwards
([[Self-Updater Guide]]). Managed environments with SmartScreen policy for apps may block
unsigned binaries regardless of MOTW — there, signing or an allow-list is the only answer.

## Uninstall, cleanly

| Route | Removes | Keeps |
|---|---|---|
| Apps & Features / Start Menu link / `--uninstall` | shortcuts, autostart, uninstall entry, install folder (delayed self-delete) | profile data |
| `installer\uninstall.ps1` | same set via script | **deletes** profile data unless `TRAYICONGUARD_KEEP_DATA` is set |
| portable | delete the exe | profile data |

Profile data (`%APPDATA%\TrayIconGuard`, `%LOCALAPPDATA%\TrayIconGuard`) survives
uninstall by design; delete the two folders for a full reset.

---

## See also

- [[Getting Started]] — the five-minute path through the wizard
- [[Command-Line Interface]] — every deployment verb
- [[Self-Updater Guide]] — keeping deployments current
- [[Security and Privacy]] — trust model, MOTW, signing status
