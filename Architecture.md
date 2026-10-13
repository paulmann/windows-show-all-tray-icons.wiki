# Architecture

Repository layout, component maps and runtime models for all three editions (v7.0.3).

## Repository map

```
├── app/                  TrayIconGuard C# solution (WPF + WinForms interop, net10.0-windows)
│   ├── TrayIconGuard.sln
│   ├── Directory.Build.props      versions, analyzers, EnableWindowsTargeting
│   └── src/TrayIconGuard/
│       ├── App.xaml(.cs)          startup, single instance, CLI modes, exception nets
│       ├── Views/MainWindow.*     tabs, toolbar, status bar, tray icon owner
│       ├── ViewModels/            MVVM without toolkits (INPC + RelayCommand)
│       ├── Models/                TrayIconEntry, AppSettings, LogEntry
│       ├── Services/              guard, registry, monitor, explorer, settings, logs, autostart, theme
│       ├── Interop/NativeMethods  RegNotifyChangeKeyValue + window activation
│       ├── Themes/                Light.xaml, Dark.xaml, Controls.xaml
│       └── Assets/app.ico         generated multi-size icon
├── powershell/
│   ├── Enable-AllTrayIcons.ps1 / Disable-... / Watch-...   thin entry wrappers
│   └── modules/ShowAllTrayIcons/
│       ├── ShowAllTrayIcons.psd1/.psm1   manifest + ordered loader
│       ├── Classes/               Enums (flags), TrayPolicy (path constants), TrayIconInfo, TrayStatusReport
│       ├── Private/               platform guard, logging, native P/Invoke, registry core, explorer core, ShouldProcess gate
│       └── Public/                12 exported commands, one file each
├── bat/                  Show-AllTrayIcons.bat + two launchers (ASCII, CRLF)
├── tests/                Pester 5/6: meta (any OS) + functional (Windows) + launcher runtime (Windows)
├── installer/            TrayIconGuard.iss (Inno Setup 6, per-user)
├── docs/                 deep-dive docs mirrored by this wiki
├── .github/workflows/    CI: analyze → test → verify → build → publish → package → release
├── .vscode/              tasks (Ctrl+Shift+B), launch configs, extensions
├── build.ps1             orchestrator (8 tasks)
└── LEGACY-NOTICE.md      frozen pre-7.0 files retained at repo root
```

## GUI component graph

```mermaid
flowchart TD
    APP[App.xaml.cs<br/>mutex, CLI modes, exception nets] --> MW[MainWindow<br/>tabs + tray icon]
    MW <--> VM[MainViewModel<br/>collections, commands, settings proxies]
    VM --> G[IconGuardService<br/>scan/promote orchestrator]
    G --> R[TrayRegistryService<br/>raw HKCU IO]
    G --> M[RegistryMonitor<br/>RegNotifyChangeKeyValue + debounce]
    G --> E[ExplorerService<br/>kill/wait/start]
    VM --> S[SettingsService<br/>atomic JSON]
    VM --> L[LogService<br/>daily files + UI ring]
    VM --> A[AutostartService<br/>HKCU Run]
    APP --> T[ThemeService<br/>system light/dark swap]
    MW --> N[WinForms NotifyIcon<br/>menu, balloons]
```

Threading rules: monitor and scans run on thread-pool tasks; scans are
interlocked-single-flight; all UI mutations marshal via `Dispatcher.BeginInvoke`;
services never reference WPF types except `ThemeService`; `TrayIconEntry` implements
INPC so rows update live.

## Module loader order

`Classes` (enums → policy → info → report) → `Private` (alphabetical) → `Public`
(alphabetical) → `Export-ModuleMember` from `Public/*.ps1` base names. Strict mode
3.0; native P/Invoke type compiles at import on **every** OS (a deliberate
cross-platform compile gate — see [Independent Audits](Independent-Audits)).

## Watcher pipeline (shared logic)

```mermaid
sequenceDiagram
    participant Mon as RegistryMonitor
    participant G as Guard/Watcher core
    participant Reg as NotifyIconSettings
    participant UI as UI / streams / log
    Mon->>G: change signaled (debounced) or heartbeat
    G->>Reg: enumerate subkeys + values
    Reg-->>G: entries
    G->>G: diff known ids (discoveries)
    G->>Reg: IsPromoted=1 for hidden, non-excluded
    G->>UI: events (promoted/discovered/scan result)
    opt auto-restart and cooldown ok
        G->>G: ExplorerService.RestartAsync()
    end
```

## Build system & CI

`build.ps1` tasks map 1:1 to CI steps on `windows-latest`; `PublishExe` is
self-contained single-file by default; `Package` stages `gui/ + bat/ + powershell/ +
docs/ + installer/ + licenses` into one ZIP. GitHub release job attaches the ZIP on
`v*` tags. Details: [Build from Source](Build-from-Source),
[Testing & QA](Testing-and-QA).

## Design invariants (do not regress)

1. Zero NuGet dependencies in the GUI (offline, supply-chain-safe builds).
2. Registry paths only from `TrayPolicy` / `TrayRegistryService` — no literals.
3. Public contract stable: command names, parameters, exit codes (additions allowed).
4. Machine-readable paths keep stdout pure (information stream for announcements).
5. No admin rights, no telemetry, no network at runtime, no self-update.
6. BAT stays ASCII + CRLF; PS stays analyzer-clean at `Warning` severity.

## Related

- [How It Works](How-It-Works) — registry-level mechanics
- [Testing & QA](Testing-and-QA) — gates that protect these invariants
- [CLI Reference](CLI-Reference) — surface of every component
