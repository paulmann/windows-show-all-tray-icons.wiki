# Build from Source

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| .NET SDK | **10.0.x** (`global.json`: 10.0.100, `rollForward: latestMinor`) | compiling `TrayIconGuard` |
| PowerShell | 7.6+ LTS | module, `build.ps1`, tests |
| VS Code | any | recommended editor (`.vscode/` ready) |
| Inno Setup | 6.x | optional installer packaging |

> [!NOTE]
> **SDK ≠ Runtime.** Building needs the SDK; *running* a framework-dependent EXE needs
> only the .NET 10 **Desktop Runtime**; the default **self-contained** EXE needs
> nothing. `winsdksetup.exe` is the *Windows* SDK — a different product that does not
> provide `dotnet build`.

## VS Code workflow

1. Open the folder; accept recommended extensions (C# Dev Kit, PowerShell, EditorConfig).
2. `Ctrl+Shift+B` → *Build TrayIconGuard* (Debug). `F5` → launch GUI (Windows) or PS scripts.
3. Tasks include *Analyze PowerShell*, *Run Pester tests*, *Full pipeline (All)*.

## CLI workflow

```powershell
./build.ps1                          # All: Analyze → Test → Verify → Build → Publish → Package
./build.ps1 -Task Analyze            # PSScriptAnalyzer (0 findings gate) + BAT hygiene
./build.ps1 -Task Test               # Pester (Windows runs the full 91-case suite)
./build.ps1 -Task Verify             # parse + import + 12 exports + help presence
./build.ps1 -Task PublishExe                          # self-contained single file (default)
./build.ps1 -Task PublishExe -FrameworkDependent      # small EXE, needs Desktop Runtime
./build.ps1 -Task PublishExe -Runtime win-arm64       # Snapdragon devices
./build.ps1 -Task Package            # artifacts\ShowAllTrayIcons-<ver>-win-x64.zip
```

Manual dotnet equivalent:

```powershell
dotnet build  app/TrayIconGuard.sln -c Release
dotnet publish app/src/TrayIconGuard -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

Cross-platform note: `EnableWindowsTargeting=true` is set in `Directory.Build.props`,
so Linux/macOS can *compile* the Windows target (CI-quality checks); running the GUI
obviously requires Windows.

## Installer packaging

1. `./build.ps1 -Task PublishExe -SelfContained`
2. `& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer\TrayIconGuard.iss`
3. Output: `artifacts\installer\TrayIconGuard-7.0.3-setup.exe`
   (per-user, no UAC; tasks: autostart, apply-now, desktop icon; clean uninstall).

## Build troubleshooting

| Symptom | Cause / fix |
|---|---|
| `The current .NET SDK does not satisfy... 10.0.100` | SDK 10 missing, or `DOTNET_ROOT`/PATH points at an older install. Remove `DOTNET_ROOT` for the session; install SDK 10 |
| `dotnet` resolves to 8.x although 10 installed | Ambient `DOTNET_ROOT` (bundled toolchains). `Remove-Item Env:DOTNET_ROOT` |
| WPF/WinForms ambiguity errors | Do not add `<Using Include="System.Windows.Forms"/>`; the project intentionally removes WinForms implicit usings |
| Publish downloads nothing / offline | Fine: zero PackageReferences; runtime packs ship inside the SDK |
| SmartScreen on your build | Unsigned by design; sign per [Deployment](Deployment-and-Automation#signing-production) |

## Release checklist (maintainers)

- CHANGELOG updated; version bumped in **psd1**, `Directory.Build.props`, `.iss`,
  README badge (4 canonical places).
- `./build.ps1 -Task All` green locally; CI green on the release commit.
- `git tag v7.0.x && git push --tags` (CI attaches the ZIP).
- Clean-VM smoke: install → icons promoted → reboot → guard re-promotes → settings persist.

## Related

- [Architecture](Architecture) — what you are building
- [Testing & QA](Testing-and-QA) — the gates `build.ps1` runs
- [Installation](Installation) — distributing what you built
