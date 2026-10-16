# Glossary

Canonical terminology for this wiki. One concept, one term: the failure mode in shell
documentation is not wrong words but five words for one thing. The right-hand column lists
synonyms this wiki deliberately avoids.

---

## Contents

- [Tray and store terms](#tray-and-store-terms)
- [Guard terms](#guard-terms)
- [Data and safety terms](#data-and-safety-terms)
- [Update and distribution terms](#update-and-distribution-terms)
- [Interface terms](#interface-terms)
- [See also](#see-also)

---

## Tray and store terms

| Term | Meaning | Avoid |
|---|---|---|
| notification area | the taskbar region hosting application icons | sys tray, tray bar (as primary terms) |
| overflow flyout | the “^” popup holding icons Windows hid | overflow menu, hidden tray |
| icon store | `HKCU\Control Panel\NotifyIconSettings` subtree | tray registry |
| icon id | subkey name under the store (usually a GUID) | guid key, icon key |
| promotion / promoted | `IsPromoted=1`: icon visible on the taskbar | pinning |
| hidden | `IsPromoted=0`: icon in the overflow flyout | disabled icon |
| excluded | icon kept hidden by a wildcard rule (`icons.exclusions`) | blocked icon, banned icon |
| user-hidden | per-icon explicit hide intent (`icons.userHidden`, custom mode) | excluded (different concept) |
| decay problem | Explorer resetting `IsPromoted=0` on (re)registration | icon reset bug |
| legacy belt | optional `EnableAutoTray=0` write | legacy mode |
| HideSCA policies | `HideSCAVolume/HideSCANetwork/HideSCAPower` values under `Policies\Explorer` | system icon switches |
| TrayNotify cache | `IconStreams` / `PastIconsStream` legacy caches | icon cache (ambiguous) |

## Guard terms

| Term | Meaning | Avoid |
|---|---|---|
| guard | the reconciliation subsystem (thread + state) | monitor, daemon, service |
| watcher | the registry-notification half of the guard | listener |
| pass | one rescan-and-reconcile iteration | sweep, cycle |
| debounce | quiet period after a registry wake before a pass (default 400 ms) | delay |
| polling fallback | periodic rescan when `pollMs > 0` (Off/2/5/15 s) | interval mode |
| cooldown | minimum gap between automatic Explorer restarts (default 60 s) | debounce (different knob) |
| visibility mode | reconcile policy: full / custom / compact | profile, preset |
| reconcile | bring store values in line with the desired state | sync, fix-up |
| flap protection | requiring two consecutive fixing passes before auto-restart | restart guard |

## Data and safety terms

| Term | Meaning | Avoid |
|---|---|---|
| snapshot | schema-8 JSON capture of promotion state | restore point, image |
| auto-backup | snapshot taken before bulk changes when enabled | pre-save |
| retention | 30 newest snapshots / 14 days of logs | rotation (logs only) |
| atomic write | tmp file + replace move | safe save |
| diagnostics report | clipboard bundle from About (OS, theme, language, paths, log tail) | bug report (the report is an input to one) |

## Update and distribution terms

| Term | Meaning | Avoid |
|---|---|---|
| feed | `update/stable.json` (schema 1): version, urls, sha256, notes | update server, manifest server |
| pin | the mandatory SHA-256 hash of the served binary | checksum policy |
| rename chain | self → `.old`, new → self, `.old` deleted at reboot | swap update |
| channel | stable/beta feed selected via `feedUrl` override | ring, track |
| MOTW | Mark-of-the-Web, the Zone.Identifier ADS on downloaded files | web flag |
| embedded installer | the first-run wizard inside the executable | setup.exe (that is the Inno option) |
| portable mode | running without install registration | standalone (ambiguous) |

## Interface terms

| Term | Meaning | Avoid |
|---|---|---|
| page | one of the seven content screens | tab, view |
| nav rail | left navigation column (244 px, 64 px collapsed) | sidebar menu |
| quick actions | top-bar theme-cycle and rescan buttons | toolbar |
| state dot | tray-icon overlay: green guarding, amber paused, none off | badge |
| ui-test mode | `--ui-test [page]` render + self-PNG capture | headless GUI |
| hint card | Dashboard onboarding card (welcome / autostart) | toast (toasts are balloons) |
| balloon | notification-area toast from the tray icon | popup, notification (ambiguous) |

---

## See also

- [[How Tray Visibility Works]] — where the store terms come from
- [[The Guard Watcher]] — where the guard terms come from
- [[Configuration Reference]] — the keys behind every term above
