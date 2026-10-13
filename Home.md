# Show All Tray Icons for Windows — Wiki

![Windows 11](https://img.shields.io/badge/Windows-11-0078D6?logo=windows&logoColor=white)
![Windows 10](https://img.shields.io/badge/Windows-10-0078D6?logo=windows&logoColor=white)
![Server](https://img.shields.io/badge/Server-2019%2B-0078D6?logo=windowsserver&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-7.6%2B%20LTS-5391FE?logo=powershell&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Version](https://img.shields.io/badge/wiki_for-v7.0.3-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**Keeps every notification-area (system tray) icon visible on Windows 10, 11 and
Server — and keeps them that way.** This wiki documents the *why*, the *how*, and the
*everyday usage* of the three editions of the tool: a tray-resident **GUI**
(`TrayIconGuard.exe`), a **PowerShell 7.6+ module** (`ShowAllTrayIcons`), and a
dependency-free **BAT** utility.

> [!TIP]
> New here and just want your icons back? Jump to [Quick Start](Quick-Start) — three
> commands, no reading required.

## Start here

| I want to… | Go to |
|---|---|
| Understand what this is and which edition fits me | [Overview](Overview) · [Editions](Editions) |
| Know why Windows hides icons and why tweaks "decay" | [The Problem](The-Problem) |
| Understand the registry mechanics & the watcher | [How It Works](How-It-Works) |
| Install it (any edition, incl. enterprise) | [Installation](Installation) · [Deployment & Automation](Deployment-and-Automation) |
| Use the GUI day-to-day | [GUI Guide](GUI-Guide) |
| Script it / automate it | [PowerShell Guide](PowerShell-Guide) · [CLI Reference](CLI-Reference) |
| Build, test, contribute | [Build from Source](Build-from-Source) · [Testing & QA](Testing-and-QA) · [Contributing Guide](Contributing-Guide) |
| Fix something that misbehaves | [Troubleshooting](Troubleshooting) |

## What makes v7 different

- **Correct mechanics.** Per-icon visibility is managed where Windows itself manages
  it — `HKCU\Control Panel\NotifyIconSettings` — not via dead legacy switches or
  invented registry paths (see [How It Works](How-It-Works#correct-vs-wrong-paths)).
- **A guard, not a one-shot tweak.** Explorer resets icon visibility whenever apps
  re-register their tray icons (updates, crashes, reboots). The event-driven watcher
  re-promotes hidden icons within milliseconds — this is the feature one-shot scripts
  cannot offer ([The Problem](The-Problem#the-decay-problem)).
- **Three editions, one contract.** Same exit codes, same data locations, same
  behavior — pick GUI, PowerShell, or BAT ([Editions](Editions)).
- **Production engineering.** Analyzer gates, 91-case Pester suite, CI on
  `windows-latest`, three rounds of independent on-Windows audits with published
  defect dispositions ([Testing & QA](Testing-and-QA) · [Independent Audits](Independent-Audits)).

## At a glance

```mermaid
flowchart LR
    subgraph Windows
        NIS["HKCU\\Control Panel\\NotifyIconSettings<br/>{id} → IsPromoted"]
        EXP["explorer.exe<br/>(resets IsPromoted on app re-registration)"]
    end
    subgraph Editions
        GUI["TrayIconGuard.exe<br/>tray-resident, event-driven"]
        PS["ShowAllTrayIcons<br/>12 cmdlets, watcher jobs"]
        BAT["Show-AllTrayIcons.bat<br/>zero dependencies"]
    end
    EXP -- "hides icons again" --> NIS
    GUI -- "watch + re-promote" --> NIS
    PS  -- "watch + re-promote" --> NIS
    BAT -- "poll + re-promote" --> NIS
```

## Project

- Repository: [paulmann/windows-show-all-tray-icons](https://github.com/paulmann/windows-show-all-tray-icons)
- Current release: **v7.0.3** (see [Release History](Release-History))
- License: MIT — original concept by Mikhail Deynekin; v7 "Phoenix" rewrite by contributors
- Issues & ideas: [repo issues](https://github.com/paulmann/windows-show-all-tray-icons/issues) · [Roadmap & Ideas](Roadmap-and-Ideas)
