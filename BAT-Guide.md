# BAT Guide: zero-dependency edition

`bat\Show-AllTrayIcons.bat` needs nothing but stock Windows (`reg.exe`, `taskkill`,
`timeout`). Use it on locked-down PCs, in recovery sessions, or anywhere installing
a runtime is unthinkable.

## Commands

```
Show-AllTrayIcons.bat [command] [interval] [/restart]
```

| Command | Effect |
|---|---|
| `enable` | Promote every hidden icon; `EnableAutoTray=0`; remove stale `HideSCA*` |
| `disable` | `IsPromoted=0` for all; remove `EnableAutoTray` (Windows default) |
| `status` | Counts (registered/visible/hidden), legacy switch, policies, autostart |
| `backup` | `reg export` → `%LOCALAPPDATA%\ShowAllTrayIcons\backups\TrayIconsBackup.reg` (previous kept as `-prev`) |
| `restore` | `reg import` the backup (+ Explorer backup) |
| `watch N` | Guard loop: re-promote every N seconds (default 5); `Ctrl+C` stops |
| `restart` | Safe Explorer restart |
| `help` | Usage |
| *(none)* | Interactive menu (`choice`-driven) |

`/restart` (or `-restart`) may follow `enable`, `disable`, `restore` to apply
immediately. Detection uses literal `findstr /c:` matching, so it works and stays silent.

## Examples

```bat
bat\Show-AllTrayIcons.bat enable                 :: promote now
bat\Show-AllTrayIcons.bat enable /restart        :: + apply immediately
bat\Show-AllTrayIcons.bat watch 3                :: poll-guard every 3 s
bat\Show-AllTrayIcons.bat status                 :: quick health view
bat\Show-AllTrayIcons.bat backup                 :: snapshot before experiments
```

## Behavior guarantees

- **Build gate:** refuses below Windows 10 1703 (exit 2) instead of corrupting caches.
- **Correct counting:** only `HKEY_`-prefixed subkey lines are icons; root-key values
  (`Version`, `MigrationStatus`, `UIOrderList`) are never miscounted — BAT numbers
  match the PowerShell module exactly.
- **Exit codes:** `0` ok · `1` error · `2` unsupported Windows · `3` partial failure —
  deployment-safe.
- **Hygiene:** ASCII-only, CRLF, `@echo off`; logs to
  `%LOCALAPPDATA%\ShowAllTrayIcons\logs\bat.log`.

## Launchers

| Launcher | Purpose |
|---|---|
| `Run-PowerShell-Edition.bat [enable\|disable\|watch\|help] [args...]` | Bridge to the PS entry scripts (needs pwsh 7.6+); forwards up to 8 args verbatim; no `shift` usage (path-safe from any cwd) |
| `Launch-TrayIconGuard.bat [exe-args...]` | Finds `TrayIconGuard.exe` (install dirs, `artifacts\publish\win-*`, repo `bin\`) and starts it; clears `DOTNET_ROOT` for the child |

## Limitations (by design)

- No per-icon control, no JSON output, no exclusions — those live in the
  PowerShell/GUI editions.
- The `watch` loop polls (no registry notifications in pure BAT); intervals of 3–5 s
  are a good balance.

## Related

- [Editions](Editions) — when BAT is the right tool
- [CLI Reference](CLI-Reference) — full command/flag tables
- [Troubleshooting](Troubleshooting) — counts, exit codes, logs
