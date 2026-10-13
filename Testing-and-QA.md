# Testing & QA

Quality strategy for v7.0.3: layered gates that run locally, in CI, and — uniquely —
on real Windows through independent audit rounds.

## The gate ladder

```mermaid
flowchart LR
    A[Static parse<br/>every .ps1/.psm1] --> B[PSScriptAnalyzer<br/>0 findings at Warning]
    B --> C[BAT hygiene<br/>ASCII + CRLF + header]
    C --> D[Module contract<br/>12 exports, help present]
    D --> E[Pester meta suite<br/>any OS]
    E --> F[Pester functional<br/>Windows only]
    F --> G[Pester launcher runtime<br/>Windows only]
    G --> H[dotnet build<br/>0 errors / 0 warnings]
    H --> I[publish + package]
```

## Pester matrix

| Suite | File | Runs on | Contents |
|---|---|---|---|
| Meta | `tests/Module.Meta.Tests.ps1` | any OS | manifest integrity (exports == `Public/*.ps1`), syntax parse of every script, comment-help presence, analyzer gate, BAT hygiene, csproj sanity (zero `PackageReference`, manifest DPI/asInvoker), launcher statics (no `shift`, `%~dp0` captured first), native P/Invoke type compiles at import, machine-readable WhatIf routing |
| Functional | `tests/Module.Functional.Tests.ps1` | Windows (self-skips elsewhere) | synthetic icon subkey lifecycle, per-icon set, enable/disable/WhatIf/exclusions, backup→restore round-trip, watcher poll pass, autostart idempotence; **snapshots and restores the user's live icon state** around the suite |
| Launcher runtime | `tests/BatLaunchers.Functional.Tests.ps1` | Windows | *actually executes* BAT launchers: `help` from repo root and from `bat\`, `enable/disable -AsJson -WhatIf` (exit 0 + parseable JSON), `Show-AllTrayIcons.bat help|status`, no FINDSTR noise; ComSpec-independent |

Runtime case count: **91** (70 execute on Linux; 21 are Windows-only and self-skip).
A Windows run must show **0 skipped** — that is the anti-"13 skipped" rule born in
audit round 1.

> [!IMPORTANT]
> Pester 6 parses `Should` arguments with its own parser: bare computed expressions
> as positional arguments (e.g. `Should -Match [regex]::Escape($s)`) mis-bind.
> Tests use literals, parenthesized expressions, or `.Contains() | Should -BeTrue` —
> compatible with Pester 5 **and** 6.

## Analyzer & hygiene

- `PSScriptAnalyzerSettings.psd1`: Error+Warning severities, explicit rule set incl.
  consistent indentation; per-file suppressions carry written justifications
  (e.g. `PSUseSingularNouns` for the product names `Enable-AllTrayIcons`).
- BAT hygiene: ASCII-only bytes, CRLF endings, `@echo off` first line — enforced for
  every `bat/*.bat`.
- C# : analyzers at `latest`, warnings treated as reportable; current state
  **0 warnings** (the sole historical warning, WFO0003 DPI-in-manifest, is suppressed
  with a comment because WPF *requires* PerMonitorV2 in the manifest).

## CI (`.github/workflows/ci.yml`)

`windows-latest`: PS ≥ 7.6 gate → .NET 10 setup → Analyze → Verify → **full Pester
(functional included)** → Build → Publish (self-contained) → Package → artifact
upload; `v*` tags attach the ZIP to a GitHub Release.

## Independent audits (external verification)

Three rounds on real Windows 11 (build 26300) by an external agent with measured
evidence; every defect fixed at root cause and regression-tested. Numbers and
dispositions: [Independent Audits](Independent-Audits).

## Running the gates yourself

```powershell
./build.ps1 -Task Analyze
./build.ps1 -Task Verify
./build.ps1 -Task Test          # Windows: expect 91/0/0
dotnet build app/TrayIconGuard.sln -c Release
```

> [!WARNING]
> The functional suite promotes/demotes **real** icons during the run (it restores
> them afterwards, and a manual `Get-TrayIcon | ConvertTo-Json` snapshot before the
> run is still good practice on a production machine).

## Related

- [Independent Audits](Independent-Audits) — what real-Windows testing caught
- [Architecture](Architecture) — invariants the gates protect
- [Build from Source](Build-from-Source) — toolchain for the gates
