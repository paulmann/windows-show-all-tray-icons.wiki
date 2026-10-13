# Roadmap & Ideas

Living backlog. Status legend: `planned` (scoped), `idea` (needs design),
`rejected` (decided against, with reason). Community input welcome via
[issues](https://github.com/paulmann/windows-show-all-tray-icons/issues).

## Planned

- **WinGet manifest** — publish `ShowAllTrayIcons.TrayIconGuard` once release
  artifacts are stable; requires signed binaries for smooth SmartScreen UX.
- **Icon preview column** in the GUI list — render `IconSnapshot` binaries to bitmaps
  (read-only display; no registry semantics change).
- **Per-app rules UI** — first-class promote/hide/exclude rules with persistence,
  replacing raw exclusions text (engine already supports patterns).
- **MSIX packaging** evaluation for store-less enterprise deployment (per-user,
  no admin), if signing infrastructure lands first.
- **Localization** groundwork: resource dictionaries for GUI strings (English first
  class remains), docs stay English.

## Ideas

- Tray-icon **order awareness** research (taskbar layout APIs are undocumented and
  monitor-specific — likely stays read-only).
- **Session telemetry-free stats**: local-only counters dashboard (promotions/day,
  most-hiding apps) from existing logs.
- **Watcher profiles** (work/home) switching exclusion sets.
- **Windows Event Log** mirror option for enterprise monitoring (opt-in).
- **ARM64 CI lane** once arm64 runners are available (cross-publish already works).
- **Companion PowerShell predictor/completions** for the cmdlets (PSReadLine plugin).
- **Config-as-code**: import/export exclusions + settings as a versionable YAML/JSON
  profile for fleet consistency.

## Rejected (with reasons)

- **Machine-wide / SYSTEM mode** — per-icon visibility is a per-user Windows concept;
  a SYSTEM hive write would be wrong, not powerful. (Pre-7.0 "AllUsers" claims were
  removed for this reason.)
- **Self-updater** — supply-chain risk outweighs convenience; use winget/Intune/CI
  artifacts instead.
- **Taskbar layout manipulation (`StuckRects3`)** — monitor/resolution-specific binary
  state; corrupts layouts on other displays.
- **Telemetry of any kind** — project principle: zero network at runtime.
- **Hiding the overflow chevron via undocumented shell hooks** — fragile across
  Windows updates; outside the "supported mechanisms only" rule.

## Contribution pipeline for ideas

1. Issue with scenario + proposed contract change (if any).
2. Design note in issue (registry mechanics, exit codes, docs impact).
3. PR with tests (execution tests for user-facing behavior — see
   [Testing & QA](Testing-and-QA)) and wiki/docs updates.

## Related

- [Release History](Release-History) — what shipped and why
- [Contributing Guide](Contributing-Guide) — rules of engagement
