# Release History

SemVer + [Keep a Changelog](https://keepachangelog.com). Full detail lives in the
repo's `CHANGELOG.md`; this page is the wiki digest with context.

## 7.0.3 — 2026-10-13 (current)

Third audit round. The round-2 runtime tests, executed on Windows for the first
time, caught a real defect — and the fix made machine-readable output trustworthy:

- **Pure-JSON stdout**: `-AsJson -WhatIf` no longer mixes `What if:` host text into
  stdout (new `Invoke-ShouldProcess` gate; announcements on the information stream).
  `Restore-TrayIconState` gained `-AsJson`.
- **Self-contained publish by default** (opt-out `-FrameworkDependent`) — immune to
  ambient `DOTNET_ROOT` and missing Desktop Runtime; launcher clears `DOTNET_ROOT`.
- Launcher tests no longer depend on `$env:ComSpec`.
- New regression tests for the WhatIf routing; docs: SDK-vs-Runtime, DOTNET_ROOT.

## 7.0.2 — 2026-10-13

Second audit round (all nine 7.0.1 fixes confirmed on Windows; Pester 77/0/0):

- **Launcher rewritten**: `SCRIPT_DIR=%~dp0` captured before parsing, zero `shift`,
  single-pass argument forwarding, `help` action (works without pwsh).
- `.ragraf/` ignore rule restored (lost in a round-1 rewrite).
- **Runtime launcher tests** added (execute BAT on Windows) + static guards.

## 7.0.1 — 2026-10-13

First audit round — nine root-cause fixes, the headline ones:

- Module import on Windows fixed (CS0105); native type compiles on every OS since.
- Wrapper type-binding and `-Force`/`-Confirm` contract fixes; `-WhatIf` forwarding.
- BAT `/restart` literal matching and correct icon counting (no false exit 3).
- `.agent/` untracked; legacy files question opened for the owner.

## 7.0.0 "Phoenix" — 2026-10-12

Complete rewrite, no backward compatibility:

- Correct registry mechanics (`NotifyIconSettings\IsPromoted` primary; correct
  `Policies\Explorer` cleanup; legacy switches demoted to belt-and-suspenders).
- **The guard**: event-driven watcher in GUI, PowerShell (`-AsJob`), BAT loop.
- GUI edition `TrayIconGuard` (WPF, .NET 10, zero NuGet, tray-resident, themes,
  balloons, single instance, headless modes).
- PowerShell module: 12 cmdlets, JSON backups schema v7, per-icon control,
  exclusions, autostart management, safe Explorer restart.
- BAT edition: menu + CLI + watch loop, build gate, logging, exit codes.
- Engineering: analyzer gates, Pester strategy, CI, Inno Setup, VS Code workspace,
  docs set, MIT license retained with original attribution.

## Pre-7.0 (legacy upstream)

- 6.x — monolithic "Enterprise" `Enable-AllTrayIcons.ps1` (superseded; contained
  misleading Group-Policy claims and a self-updater).
- 4.x — BAT tool around `EnableAutoTray` + `.reg` tweaks with invalid paths.
- Original concept and repository: **Mikhail Deynekin** (MIT).
- The four legacy files remain at repo root **frozen** for URL compatibility —
  see `LEGACY-NOTICE.md` (removal is an open owner decision with a documented procedure).

## Where to get releases

GitHub Releases (tag `v7.0.x`) attach the portable ZIP built by CI. Building yourself:
[Build from Source](Build-from-Source). Verify downloads against published SHA-256
sums where available.

## Related

- [Independent Audits](Independent-Audits) — what each 7.0.x fixed and how it was proven
- [Roadmap & Ideas](Roadmap-and-Ideas) — where the project may go next
