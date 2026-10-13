# Contributing Guide

Thanks for considering a contribution! The project has unusual rules because its
history taught them the hard way (three external audit rounds). They keep the
Windows-only behavior honest.

## Ground rules

- **PowerShell 7.6+ only.** No Windows PowerShell 5.1 shims, ever.
- **C#: zero NuGet dependencies.** The GUI must build offline with only the .NET 10 SDK.
- **Correct registry paths only**, sourced from `TrayPolicy` / `TrayRegistryService`.
  Never reintroduce `...\Explorer\NotifyIconSettings` or non-`Policies` `HideSCA*`.
- **Public contract stable**: command names, parameters, exit codes. Additions ok,
  breaking changes need a major version + migration note.
- **English everywhere**: code, comments, docs, UI strings, commits, wiki.
- **BAT hygiene**: ASCII-only, CRLF, `@echo off` first line (CI-enforced).
- **Surgical edits** to shared config files (`.gitignore` etc.) — no whole-file rewrites.

## Development loop

```powershell
./build.ps1 -Task Analyze    # 0 analyzer findings + BAT hygiene
./build.ps1 -Task Verify     # parse, import, 12 exports, help present
./build.ps1 -Task Test       # Windows: 91/0/0 expected (0 skipped!)
./build.ps1 -Task BuildExe   # 0 errors / 0 warnings
```

VS Code: `Ctrl+Shift+B` builds the EXE, `F5` launches it (Windows) or the PS scripts.

## Adding a module command

1. `powershell/modules/ShowAllTrayIcons/Public/<Verb-Noun>.ps1` (approved verbs,
   full comment-based help with `.EXAMPLE`s).
2. Add the name to `FunctionsToExport` in the `.psd1`.
3. Registry constants go to `Classes/TrayPolicy.ps1`.
4. Tests: meta assertions that pass on any OS; Windows-only behavior guarded with
   `-Skip:(-not $IsWindows)` **and** executed in CI on `windows-latest`.
5. Update [CLI Reference](CLI-Reference) and this wiki where user-facing.

## Changing the GUI

- MVVM discipline: no business logic in `Views/`; services avoid WPF types except
  `ThemeService`.
- Background→UI via `Dispatcher.BeginInvoke` only.
- New settings: `AppSettings` property (auto-serialized) → `MainViewModel` proxy →
  Settings tab control → settings-key table in [GUI Guide](GUI-Guide).
- User-facing behavior changes require **execution tests** (the launcher suite is
  the template), not text scans.

## Pester notes (5 and 6 compatible)

- Never pass bare computed expressions positionally to `Should`
  (`Should -Match [regex]::Escape($s)` mis-binds on Pester 6). Use literals,
  parenthesized expressions, or `.Contains() | Should -BeTrue`.
- Functional suites must snapshot/restore live user state (the existing suite does).
- Keep the Windows skip-count honest: meta tests run everywhere; Windows-only suites
  self-skip elsewhere and must show **0 skipped** on Windows.

## PR checklist

- [ ] `./build.ps1 -Task All` green locally
- [ ] No new analyzer findings / build warnings
- [ ] Tests added/updated; CHANGELOG entry under *Unreleased*
- [ ] Docs + wiki touched if behavior changed
- [ ] One logical change per PR; squash-merge preferred
- [ ] No legacy-file edits (they are frozen — see `LEGACY-NOTICE.md`)

## Wiki contributions

Wiki sources live in `wiki/` in the repo and are synced to the GitHub wiki repo.
Follow the style guide in `.agent/WIKI-PLAN.md` (alerts, mermaid, tables, relative
links) and run `wiki/tools/check-wiki.py` before PRs.

## Conduct

Pragmatic and kind. Correctness and reversibility beat cleverness; a boring fix with
a regression test merges faster than a clever one without.

## Related

- [Testing & QA](Testing-and-QA) · [Independent Audits](Independent-Audits)
- [Build from Source](Build-from-Source) · [Architecture](Architecture)
