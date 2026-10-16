# Changelog and Versioning

Three generations in one repository: script tools (tags through v6.2), the C# “Phoenix”
rewrite (v7.0.3), and the native “Aurora” line (v8.x). This page gives the tag timeline,
the per-release content of v8, and — because honesty outranks tidiness — the complete
record of version-string drift measured across source, resources, scripts, feed and shipped
binaries, plus the documentation divergences found during this wiki's audit.

> **Status update — 2026-10-16:** everything below is the 8.4.0-era audit record, kept on
> purpose. The drift it documents was fixed in **v8.4.1** (single-sourced version, About
> z-order, install scope) and the line continued through **v8.6.0** (theme mapping, tray menu
> discipline, About chip without a second GDI+ measure, CI feed contract) and **v8.6.1**/**v8.6.2** (CLI output now survives
> `>`/pipe redirection; invalid arguments report their reason). The 8.3.0/8.4.0/8.4.1/8.6.0
> releases and tags were deleted; **v8.6.3 is the only 8.x release**.

---

## Contents

- [Tag timeline](#tag-timeline)
- [v8 release notes](#v8-release-notes)
- [Where the version lives (and drifts)](#where-the-version-lives-and-drifts)
- [The 8.4.0 reproducibility gap](#the-840-reproducibility-gap)
- [Documentation divergences on record](#documentation-divergences-on-record)
- [Feed and release rules](#feed-and-release-rules)
- [See also](#see-also)

---

## Tag timeline

| Tag | Date | Generation | Content |
|---|---|---|---|
| v6.2 | 2025-11 | scripts | BAT “Configuration Tool 4.1”, 6,277-line PS1 “6.2 Enterprise”, two `.reg` files |
| v7.0.3 | 2026 | Phoenix | C# WPF GUI + PowerShell module + BAT edition, Pester tests, mechanics canon, LEGACY-NOTICE audit |
| v8.3.0 | 2026-10-16 | Aurora | native rewrite through updater/modes/store kit (see notes below) |
| v8.4.0 | 2026-10-16 | Aurora | **feed-only tag**: `update/stable.json` bump + script execute bits; no source changes (release and tag removed 2026-10-16) |
| v8.4.1 | 2026-10-16 | Aurora | restored the lost 8.4.0 sources (install scope, About buttons, z-order fix), version single-sourcing (release and tag removed 2026-10-16) |
| v8.6.0 | 2026-10-16 | Aurora | theme-segment mapping, icon list repaint, tray-menu discipline, LegalCopyright, CI feed contract (`make_feed.py`) (release and tag removed 2026-10-16) |
| v8.6.1 | 2026-10-16 | Aurora | CLI output reachable through redirection (incomplete - see 8.6.2), argument errors reported (release and tag removed 2026-10-16) |
| v8.6.2 | 2026-10-16 | Aurora | redirected stdout survives `AttachConsole` (`SetStdHandle` restore), verified on the shipped `WINDOWS_GUI` binary (release and tag removed 2026-10-16) |
| **v8.6.3** | **2026-10-16** | **Aurora** | **current release**: the guard waits on the registry notification, so event-driven mode (`pollMs: 0`) reconciles; `Stop()` no longer closes handles a live thread uses |

Commit range of the studied history: 2025-11-21 → 2026-10-16, 48 commits on `main`.

## v8 release notes

From the repository `CHANGELOG.md` (which itself stops at 8.3.0 — see divergences):

- **8.0.0 “Aurora”** — ground-up native C++17 rewrite: zero-dependency static exe, Fluent
  custom-drawn UI (7 pages), guard engine, CLI with exit codes, backups, logs, i18n base
  EN/RU, wine screenshot matrix, CI.
- **8.1.0** — embedded dependency-free installer: first-run wizard (folder, autostart,
  Desktop/Start Menu shortcuts, portable option), Apps & Features entry, `--uninstall`.
- **8.2.0** — i18n at scale: 30 locales with sparse id-tagged packs and per-string English
  fallback, OS auto-detect, native-name picker; `docs/I18N.md`.
- **8.2.1** — Windows 11 SxS launch failure fixed: canonical embedded manifest (single
  `supportedOS`, minimal `windowsSettings`); build-script manifest gate added.
- **8.3.0** — tray menu fixed (legacy callback version) and extended (visibility modes,
  author site); guard modes full/custom/compact; per-icon user-hidden intent; drag-reorder;
  author block; license MIT → **PolyForm Noncommercial 1.0.0**; toggle redesign; git-based
  self-updater (feed + SHA-256 + rename-chain apply, `--check-update`/`--update-now`,
  opt-in auto-check); MSIX store kit; SmartScreen guide.
- **8.4.0** — published as feed + release assets; the tag carries no source changes (next
  section).
- **8.4.1** — restored the 8.4.0 sources that had been lost, About z-order fix (buttons were
  invisible since 8.0.0), install-scope wizard, every version banner taken from `version.h`.
- **8.6.0** — theme-segment mapping fixed, tray icon list repaint, tray-menu
  `SetForegroundWindow`/`WM_NULL` discipline, About chip without a second GDI+ measure,
  `LegalCopyright` corrected, CI publishes assets **and** pins the feed from the served bytes.
- **8.6.1** — first attempt at the CLI output fix, plus reported argument errors. The attempt was
  **incomplete**: it queried `GetStdHandle` *after* `AttachConsole`, which replaces the standard
  handles — the released GUI build still produced 0 bytes for `--status --json > state.json`.
- **8.6.2** — the fix that works in the shipped build: inherited `stdout`/`stderr` are saved
  before attaching and restored with `SetStdHandle`; `CONOUT$` is bound only when nothing was
  inherited. Verified **on the released executable** (`WINDOWS_GUI`): `--status --json > file` =
  20 587 bytes of valid JSON (8.6.0/8.6.1: 0), `--version > file` = 52 B, `--help > file` =
  1 321 B, `| findstr` receives all 432 lines, unknown arguments exit 1 with a message.
- **8.6.3** — the guard watcher: the thread now waits on {stop, registry, wake}, so the
  notification armed with `RegNotifyChangeKeyValue` is actually observed and event-driven mode
  reconciles (verified on the released binary: `IsPromoted = 0` forced on a real icon is restored
  within ~2.5 s, `[EVENT] promoted 3 icon(s)`), `Stop()` closes handles only after a successful
  join, and `Resume()` wakes the loop immediately.

## Where the version lives (and drifts)

The intended single source of truth is `src/core/version.h` (`kVersion`, the numeric triple,
`TIG_VERSION_A`), mirrored by hand into four places per `Updater_SKILL.MD` §3. Measured
state at the studied commit, plus the shipped release binary:

| Location | Value | Status |
|---|---|---|
| `update/stable.json` `version` | 8.4.0 | feed of record |
| git tag | v8.4.0 | exists |
| release exe `--version` / PE FileVersion | 8.4.0 / 8.4.0.0 | shipped binary |
| `src/core/version.h` | 8.3.0 | **stale vs feed/tag** |
| `resources/resources.rc` File/ProductVersion | 8.3.0.0 | stale |
| `resources/app.manifest` assembly version | 8.3.0.0 | stale |
| `src/core/installer.cpp` DisplayVersion | 8.3.0 (hardcoded) | stale + hardcoded |
| `scripts/package.sh` VER | 8.3.0 | stale |
| `store/AppxManifest.xml` / `make_msix.ps1` | 8.3.0.0 / 8.3.0 | stale |
| `CMakeLists.txt` project VERSION | 8.0.0 | stale |
| `installer/install.ps1` `$version` | 8.0.0 | stale |
| `installer/TrayIconGuard.iss` MyAppVersion | 8.0.0 | stale |
| `--help` banner string | 8.1.0 (hardcoded, also in shipped 8.4.0 exe) | hardcoded drift |
| `--status` banner / `--status --json` `app` | 8.0.0 (hardcoded, also in shipped exe) | hardcoded drift |
| About diagnostics header | 8.0.0 (hardcoded, also in shipped exe) | hardcoded drift |
| PE `LegalCopyright` | “…contributors, MIT” in repo **and** in the shipped 8.4.0 exe | license changed to PolyForm at 8.3.0 |

Consequences users can observe: the shipped 8.4.0 executable prints three different version
banners depending on the verb; a binary built from the public tag reports 8.3.0 and
therefore keeps seeing the 8.4.0 feed as newer (the update itself terminates correctly,
because the delivered binary reports 8.4.0). The fix bundle shipped with this wiki
consolidates every banner onto `kVersion` and bumps the tree to a coherent 8.4.1.

## The 8.4.0 reproducibility gap

Evidence, itemized:

1. `git diff v8.3.0..v8.4.0` touches only `update/stable.json` and file modes — no source.
2. `version.h` at the v8.4.0 tag reads 8.3.0; the release executable's version resource
   reads 8.4.0.0 — so the released bytes were produced from an unpublished tree.
3. The release binary's UTF-16 strings contain `8.4.0`, `PolyForm`, `Noncommercial` and
   `per-user`, but **not** `All users`, `AllUsers` or `Wiki` — the feed's release notes
   advertise an install-scope choice and About buttons that exist in neither the published
   source nor the shipped binary.
4. CI builds from tags; a CI-built v8.4.0 asset would have reported 8.3.0, so the published
   asset did not come from that pipeline at that tag.

Operator guidance: treat release hashes (published in `SHA256SUMS` and pinned in the feed)
as the verification anchor; treat the tag as history, not as a reproducible recipe, until
the version-bump commit lands. The fix bundle's `REPORT.md` documents a reproducible
8.4.1 publication path.

## Documentation divergences on record

Found by cross-reading docs against code at `124e849`; each is a candidate doc fix:

| Document | Claim | Code reality |
|---|---|---|
| `docs/USER-GUIDE.md` (tray menu) | menu includes *Restart Explorer* | menu has Show, modes, Promote all, Pause/Resume, Author site, Exit |
| `docs/USER-GUIDE.md` (first run, Appearance) | language auto-detect “EN/RU”; picker “Auto / English / Русский” | 30 locales since 8.2.0 |
| `docs/ARCHITECTURE.md` | `update` = “manual WinHTTP GET releases/latest”; `lang/` = “EN/RU tables”; worker→UI = `WM_APP+1` | feed JSON + SHA-256 with releases fallback; 30 packs; registered guard message with `WM_APP+1` fallback |
| `README.md` quick start | asset named `TrayIconGuard-8.0.0-win-x64.zip`; badge claiming roughly 800 KB | release assets are versioned per release; measured 1,052,672 B (HEAD) / 1,076,224 B (8.4.0) |
| `docs/BUILD.md` | MSVC users must hand-replace GNU link flags | CMakeLists has an MSVC branch |
| `CHANGELOG.md` | top entry 8.3.0; duplicated headings for 8.2.1/8.2.0/8.1.0/8.0.0 | no 8.4.0 entry exists despite tag+feed |
| `Updater_SKILL.MD` | timeouts “8/10/60 s” | code sets 8/8/10/60 (resolve/connect/send/receive) |

## Feed and release rules

From `Updater_SKILL.MD`: versions strictly increase; feeds are never rewritten (publish a
new version instead); binaries live in release assets while the feed lives in git; channel
selection only via `feedUrl` override; asset names must match feed URLs; after signing,
re-hash and republish. The repository's own 8.4.0 publication violated the spirit of rule
“bump in one place, mirror everywhere” by publishing the feed without the source bump — the
gap this page records.

---

## See also

- [[Legacy Script Editions]] — the v6/v7 half of the timeline, with code
- [[Self-Updater Guide]] — feed contract and the 8.4.0 caveat for operators
- [[Features Overview]] — what each generation could do
- [[Building from Source]] — producing coherent versions yourself
