# Independent Audits: three rounds on real Windows

> [!NOTE]
> **Historical record.** This page documents the three v7 "Phoenix" audit rounds on real
> Windows hardware and is retained for provenance — the defect IDs it defines (P0-1, P1-1,
> P1-2, N1…) are cited by comments in the v7 source tree. Current documentation starts at
> [[Home]]; the v8-line audit performed for this wiki (2026-10-16, build+execution based)
> is recorded in [[Changelog and Versioning]] and [[Security and Privacy]].


This project ships with an unusual property: its Windows behavior was verified by an
**external audit agent** on a physical Windows 11 (build 26300, pwsh 7.6.6,
PSScriptAnalyzer 1.25.0, Pester 6.2.0) in three rounds, with per-defect measurements.
All findings were fixed at root cause — no suppressions, no test weakening — and each
fix carries a regression test. This page is the public record.

## Round 1 (v7.0.0 → v7.0.1) — nine defects

Linux CI could not see Windows-only failures (native P/Invoke compiled behind an
`$IsWindows` guard; functional tests self-skipped). The audit found:

| ID | Defect | Fix |
|---|---|---|
| P0-1 | Module failed to import **on Windows**: `Add-Type -UsingNamespace` duplicated a using-directive (CS0105) | Parameter removed; native type now compiles at import on **every** OS — the guard that hid the bug is gone |
| P0-2 | Entry wrapper cast to module-scoped `[TrayFixComponents]` (invisible to callers) | String pass-through; wrappers gained `-WhatIf/-Confirm` forwarding |
| P0-3 | `-FromBackup` splatted non-existent `-Force` onto `Restore-TrayIconState` | Standard `Confirm=$false` suppression |
| P0-4 | Watcher wrapper blocked by P0-1 | fixed via P0-1 |
| P1-1 | BAT `/restart` never matched (`findstr` parsed it as switches) + FINDSTR noise | literal `findstr /i /c:"…"` |
| P1-2 | BAT counted root-key value lines as icons → false `Failed`, exit 3 on healthy machines | scan loops filter `HKEY_`-prefixed subkey lines; counts now equal the module's |
| P2-1/P2-2 | `.gitignore` leading-space rule; docs listed a non-existent `-Latest` | corrected |
| P2-3 | Agent coordination files tracked in the public repo | untracked, kept on disk |

Result on Windows after fixes: **Pester 77 passed / 0 failed / 0 skipped**, analyzer 0,
BAT counts 76/58/18 == module.

## Round 2 (v7.0.1 → v7.0.2) — two blockers + a test gap

| ID | Defect | Fix |
|---|---|---|
| N1 | `Run-PowerShell-Edition.bat` broken for every action: cmd `shift` shifts `%0`, corrupting `%~dp0` | script dir captured first; **zero `shift`**; single-pass arg forwarding; `help` action added |
| N2 | `.gitignore` lost the `.ragraf/` rule in a whole-file rewrite | rule restored; "surgical edits only" became a project rule |
| N3 | No test ever *executed* the launchers | new Windows-only runtime suite (8 cases) + cross-platform static guards |

Also confirmed on Windows: headless GUI `--promote-all` → "18 promoted, 76/76
visible, 0 failed".

## Round 3 (v7.0.2 → v7.0.3) — the tests bite

The round-2 runtime suite, executed on Windows for the first time, failed 3 of 88 —
and those failures were a **real product defect**:

| ID | Defect | Fix |
|---|---|---|
| R3-1 | `-AsJson -WhatIf` polluted stdout: `ShouldProcess` prints "What if:" to the *host* → stream 1 under redirection; not suppressible via `-InformationAction`/`6>$null` (measured both by audit and in the project sandbox) | new gate `Invoke-ShouldProcess`: machine-readable mode announces via the **information stream** and skips `ShouldProcess`; `-WhatIf` safety unchanged |
| R3-1b | Launcher tests hard-depended on `$env:ComSpec` | explicit `%SystemRoot%\System32\cmd.exe` fallback + clear error |
| R3-2 | GUI showed "install .NET" when ambient `DOTNET_ROOT` pointed at a bundled .NET 8 | **self-contained publish by default**, launcher clears `DOTNET_ROOT`, docs explain SDK-vs-Runtime |
| R3-3 | Reporting risk ("pending" marks while Windows ran red) | PROGRESS/CHANGELOG carry measured numbers only |

## Lessons institutionalized (repo rules)

1. Native code compiles on every OS at import — platform guards must not hide compile errors.
2. Wrappers never reference module-scoped types (AST-enforced).
3. BAT: no `shift`; literal `findstr /c:`; `HKEY_` filtering; ASCII+CRLF enforced.
4. Machine-readable paths keep stdout pure (information stream for announcements).
5. Shared config files get surgical edits, never rewrites.
6. User-facing behavior changes require **execution** tests, not text scans.
7. Pester counts are per-OS by design; Windows must show 0 skipped.
8. Reports separate *measured* from *pending*; no cross-environment number reuse.

## Still unverified anywhere (honest backlog)

- Interactive GUI smoke (tray UI, themes) — only headless modes have been executed.
- `dotnet build` on a Windows SDK (Linux cross-build is the compile evidence).
- Inno Setup compile; first public CI run.

## Related

- [Testing & QA](Testing-and-QA) — the standing gate ladder
- [[Changelog and Versioning]] — version-by-version content
- [[Roadmap and Ideas]] — rules derived from these rounds

## See also

- [[Changelog and Versioning]] — v8-line changes and the 2026-10-16 audit record
- [[Security and Privacy]] — concurrency and trust findings of the v8 audit
- [[Legacy Script Editions]] — the v6/v7 artifacts the early rounds policed
- [[Roadmap and Ideas]] — audit-driven proposals for the next releases
