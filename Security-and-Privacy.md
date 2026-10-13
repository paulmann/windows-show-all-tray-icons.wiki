# Security & Privacy

## Scope statement (review-ready)

- **Privileges:** standard user only. No elevation requested or required by any edition.
- **Writes:** limited to the current user's registry hive —
  `Control Panel\NotifyIconSettings\*\IsPromoted`, legacy `EnableAutoTray`,
  stale `HideSCA*` cleanup under `Policies\Explorer`, and the HKCU `Run` value
  `TrayIconGuard` *only when you ask for autostart*. Plus own data folders:
  `%APPDATA%\TrayIconGuard`, `%LOCALAPPDATA%\TrayIconGuard`,
  `%LOCALAPPDATA%\ShowAllTrayIcons`.
- **Network:** none at runtime. No telemetry, no update phone-home (the pre-7.0
  self-update code was deliberately removed), no external endpoints.
- **Supply chain:** the GUI has **zero NuGet dependencies**; PowerShell edition is
  plain scripts; BAT edition is plain `reg.exe` calls. Build needs only the .NET SDK.
- **Persistence:** one Run value you control; uninstall removes it.

## Privacy of stored data

- Backups (JSON/`.reg`) contain icon ids, executable paths and visibility flags —
  configuration data, no credentials, no document names. Treat as user config.
- Logs contain the same class of information plus timestamps. 14-day rotation.

## Hardening notes for deployers

- Sign builds before fleet rollout; enforce WDAC/`AllSigned` as your policy demands —
  the tools neither self-elevate nor bypass policy.
- The watcher's autostart uses `-EncodedCommand` (base64 UTF-16LE) precisely to avoid
  quoting-injection classes in Run values.
- Explorer restart is always explicit (flag/button/setting) and session-local; the
  shell auto-restarts and the tool starts it manually if that fails.

## Vulnerability reporting

Do **not** open public issues for security problems. Contact the maintainer via the
repository profile or GitHub private vulnerability reporting. Include version/commit,
edition, reproduction steps, impact. Acknowledgement target: 7 days; fixes ship as
patch releases.

## Supported versions

| Version | Supported |
|---|---|
| 7.x | yes |
| ≤ 6.x (legacy upstream files) | no — known incorrect registry paths; see `LEGACY-NOTICE.md` |

## Related

- [Deployment & Automation](Deployment-and-Automation) — signing, fleet patterns
- [Independent Audits](Independent-Audits) — external verification record
