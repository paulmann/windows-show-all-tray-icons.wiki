# Roadmap and Ideas

A living backlog for TrayIconGuard v8, grounded in what the repository already tracks or
what this wiki's audit surfaced. Status legend: **tracked** (named in repository docs),
**proposed** (needs design), **rejected** (decided against, with reason). The v7-era
backlog lived on a separate page; items still valid were carried over here, items the v8
line already shipped are noted as such.

---

## Contents

- [Tracked in the repository](#tracked-in-the-repository)
- [Proposed by this wiki's audit](#proposed-by-this-wikis-audit)
- [Carried over from the v7 backlog](#carried-over-from-the-v7-backlog)
- [Rejected, with reasons](#rejected-with-reasons)
- [How ideas become changes](#how-ideas-become-changes)
- [See also](#see-also)

---

## Tracked in the repository

| Item | Where it is tracked | Notes |
|---|---|---|
| Right-to-left layout mirroring | `docs/I18N.md` | ar/he/fa/ur are translated but render LTR; mirroring is the named future item |
| Store build install-mode preset | `docs/STORE.md` | packaged builds should preset `install.mode` when `PACKAGE_FAMILY_NAME` is present; until then the wizard's portable option is the Store-appropriate choice |
| Mica / DWM backdrop materials | project design notes | solid Fluent palettes chosen deliberately for stability; backdrop remains a future option |
| Locale coverage growth | `docs/I18N.md` contributor flow | sparse id-tagged packs make incremental completion safe; per-string English fallback keeps partial packs shippable |

## Proposed by this wiki's audit

Each of these exists because the audit found a real gap; all are small and testable:

1. **Version-drift CI gate** — one job that parses `src/core/version.h` and asserts every
   mirror (`resources.rc`, `app.manifest`, `installer.cpp`, `package.sh`, `install.ps1`,
   `.iss`, `AppxManifest.xml`, `make_msix.ps1`, `CMakeLists.txt`) agrees, and that the feed
   version is ≥ the source version. The 8.4.0 publication would have failed it.
2. **Docs-vs-code gate** — the wiki QA tooling used for this run (link/anchor/terminology
   audit) plus a checklist job that fails when `docs/USER-GUIDE.md` menu prose and the
   tray menu construction diverge.
3. **Release reproducibility note** — publish, with every release, the exact commit hash
   the assets were built from (the 8.4.0 assets cannot be tied to any public commit).
4. **Feed attestation** — optionally sign the feed JSON or publish its hash through a
   second channel (release notes), strengthening integrity-beyond-TLS for the updater.
5. **Silent-exit policy** — keep the exit-code contract but guarantee a one-line stderr
   message for every non-zero exit (the fix bundle starts this; a test should hold it).
6. **Changelog discipline** — CI check that the top CHANGELOG entry matches the tagged
   version and that headings are unique (the studied tree had neither).

## Carried over from the v7 backlog

Still meaningful for v8, restated against the native architecture:

- **WinGet manifest** — publish a package once signing infrastructure exists (smooth
  SmartScreen UX depends on it).
- **Icon preview from `IconSnapshot`** — render the store's cached bitmap in the Icons list
  as a read-only fallback when the executable is absent (display only; no registry
  semantics change).
- **Per-app rules UI** — first-class promote/hide/exclude rules editor replacing raw
  wildcard text entry; the engine already matches patterns.
- **Watcher profiles** — named exclusion/user-hidden sets (work/home) with quick switching.
- **Config-as-code** — export/import of exclusions plus guard settings as a versionable
  profile file for fleet consistency (per-user, still no policy claims).
- **Local-only statistics deepening** — promotions-per-day and most-hiding-applications
  charts derived from the existing rotating log; nothing leaves the machine.
- **Windows Event Log mirror** — opt-in mirror of guard events for enterprise monitoring.
- **ARM64 CI lane** — the cross-build pipeline is architecture-parameterizable; publish
  arm64 assets when runners are available.
- **Tray order research** — v8 shipped drag-reorder of the *list*; real taskbar order
  remains undocumented and monitor-specific, so shell-side ordering stays read-only.

Shipped since the v7 backlog was written, for the record: the self-updater (rejected in v7
as supply-chain risk, re-accepted in v8 with SHA-256 pinning and confirmation — see
[[Self-Updater Guide]]), 30-locale localization, MSIX store kit, and the embedded
installer.

## Rejected, with reasons

- **Machine-wide / SYSTEM mode** — per-icon visibility is a per-user Windows concept; a
  SYSTEM-hive write would be wrong, not powerful. The 6.x “AllUsers” claims were removed
  for this reason ([[Legacy Script Editions]]).
- **Taskbar layout manipulation (`StuckRects3`)** — monitor-specific binary state; corrupts
  other displays. The v6 `.reg` shipped such a blob; never again.
- **Telemetry of any kind** — project principle; the privacy page is one screen long
  because there is nothing to report.
- **Shell hooks to hide the overflow chevron** — undocumented interfaces break across
  Windows updates; the project's rule is supported mechanisms only.
- **Automatic silent updates** — confirmation precedes apply; the auto-check is opt-in and
  balloon-only.

## How ideas become changes

1. Issue with scenario and the contract it changes (registry mechanics, exit codes, feed
   schema, docs).
2. Design note in the issue, including which wiki page moves.
3. PR with an execution test for user-visible behavior (the v7 audit record in
   [[Independent-Audits]] is the model: per-defect measurement, regression test, no
   suppressions) plus wiki updates.

---

## See also

- [[Changelog and Versioning]] — what shipped, and what drifted
- [[Security and Privacy]] — why the rejected list stays rejected
- [[Comparison with Alternatives]] — the boundaries of the project's scope
- [[The Guard Watcher]] — where most engine-side ideas would land
