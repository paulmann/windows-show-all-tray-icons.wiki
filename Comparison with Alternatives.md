# Comparison with Alternatives

“Make all tray icons visible” sounds like a one-line tweak, which is why the solution space
is crowded with half-fixes. This page maps the problem and the October 2026 landscape:
what each approach actually touches, where it breaks, and when TrayIconGuard is the right
choice. Claims about third-party tools are limited to their published scope and model;
claims about Windows behavior are traced in [[How Tray Visibility Works]].

---

## Contents

- [The problem in one paragraph](#the-problem-in-one-paragraph)
- [Approach families](#approach-families)
- [Tool-by-tool comparison](#tool-by-tool-comparison)
  - [Feature cross-section (TrayIconGuard vs the closest alternatives)](#feature-cross-section-trayiconguard-vs-the-closest-alternatives)
- [When TrayIconGuard is the wrong tool](#when-trayiconguard-is-the-wrong-tool)
- [See also](#see-also)

---

## The problem in one paragraph

Windows 10 offered a master switch (“Always show all icons and notifications on the
taskbar”); Windows 11 removed it and left only per-icon toggles under Settings →
Personalization → Taskbar, a gap users have complained about since 2021 in Microsoft's own
forums and Q&A sites. Worse, the per-icon state (`IsPromoted`) is rewritten to `0` by
Explorer whenever an application re-registers its tray icon, so even careful manual
pinning decays after application updates and logons. A durable tool must therefore (a)
write the correct per-icon store and (b) keep reconciling it — without replacing or
hooking the shell.

## Approach families

| Family | Touches | Durability | Risk surface |
|---|---|---|---|
| Manual Settings toggles | `IsPromoted` via shell UI | decays on re-registration | none |
| `EnableAutoTray` recipes / `.reg` blobs | legacy XP–7 switch; often wrong paths | low on 10 1703+/11 | can include dangerous keys (e.g. `StuckRects3`) |
| Shell replacements | the taskbar/Explorer experience itself | high (they own the UI) | large: shell stability, update compatibility |
| Shell hooks / mods | Explorer internals at runtime | high while mod maintained | injection risk, per-mod maintenance |
| Taskbar tweakers (old taskbar) | legacy taskbar code paths | n/a on current Win11 taskbar | incompatibility |
| Registry-store reconcilers (TrayIconGuard) | `NotifyIconSettings` + optional legacy belt | high **if** the watcher actually wakes (see caveat) | small: HKCU writes only |

## Tool-by-tool comparison

| Tool / approach | Model | Tray-visibility mechanism | License / cost | Fits when |
|---|---|---|---|---|
| **Windows Settings (per-icon toggles)** | built-in | edits `IsPromoted` through the shell UI | free | a handful of icons, no decay pressure |
| **TrayIconGuard v8** | native exe, HKCU-only | correct store + reconcile watcher + per-icon GUI/CLI control, snapshots, headless mode | PolyForm Noncommercial, free | you want durability without touching the shell |
| **ExplorerPatcher** | open-source shell replacement | restores the Windows 10 taskbar/tray experience, including its behaviors | free (GPL) | you want the whole Win10 shell back, not just tray fixes |
| **StartAllBack** | commercial shell replacement | Win10-style taskbar and tray on Windows 11 | paid | same as above, commercial support preferred |
| **Windhawk + tray mods** (e.g. *Disable Tray Icons*, taskbar tray system-icon tweaks; a *TrayOrder* mod was proposed in January 2026) | runtime shell hooks, per-mod | mods alter tray behavior inside Explorer | free | you need surgical, community-maintained shell behaviors |
| **7+ Taskbar Tweaker** | taskbar tweaker | tray/taskbar behaviors on the **old** taskbar only (Win11 ≤23H2 or restored taskbar) | free | legacy taskbar setups |
| **Community `.reg` / EnableAutoTray recipes** | static registry writes | legacy switch; frequently wrong paths | free | historical interest; see [[Legacy Script Editions]] for why they fail |
| **TrayStatus** | utility | adds *new* indicator icons (Caps Lock, network, etc.); does not manage promotion of other apps' icons | freemium | a different job entirely |

Sources for third-party scope: ExplorerPatcher project site; StartAllBack coverage and
site; Windhawk mod pages (*Disable Tray Icons*; tray system-icon tweaks discussion;
TrayOrder proposal); 7+ Taskbar Tweaker site (old-taskbar limitation); TrayStatus site;
Microsoft Tech Community / Learn Q&A / SuperUser threads on the removed Windows 11 master
switch; user reports of post-update icon hiding. Links are collected in
`research/sources.md` §C of this wiki's build workspace.

### Feature cross-section (TrayIconGuard vs the closest alternatives)

| Capability | TrayIconGuard v8 | ExplorerPatcher / StartAllBack | Windhawk mods | Settings UI |
|---|---|---|---|---|
| Per-icon promote/hide with search & filters | yes | via restored Win10 UI | mod-dependent | yes, one by one |
| Wildcard exclusions | yes | no | some mods | no |
| Reconcile after app updates (watcher) | intended; **published builds need polling or the fix bundle** | shell owns UI | mod-dependent | no |
| Headless / scripted deployment (`--watch`, JSON status) | yes | no | no | no |
| Snapshots & one-click restore | yes | no | no | no |
| No shell replacement or hooking | yes | no (replacement) | no (hooking) | yes |
| Zero dependencies, ~1 MB | yes | installer + service components | Windhawk runtime | built-in |
| Works on current Windows 11 taskbar | yes | partial (restores old taskbar) | mod-dependent | yes |

## When TrayIconGuard is the wrong tool

- You want the **Windows 10 taskbar back** wholesale — a shell replacement is the honest
  answer.
- You need **machine-wide enforcement** — no tool can provide it: per-icon promotion has
  no Group Policy; only per-user configuration exists (logon scripts or GPP registry
  items targeting HKCU are the documented deployment route).
- You run **Windows 10 older than 1703** — the per-icon store does not exist; only the
  legacy belt applies.
- You require **vendor-signed binaries** for policy reasons — the project is unsigned by
  design of its community model; you would sign it yourself (the repository documents the
  exact `signtool` command and the feed re-hash step).
- You need **right-to-left layouts** — translations exist for Arabic, Hebrew, Persian and
  Urdu, but mirroring is not implemented yet.

---

## See also

- [[How Tray Visibility Works]] — the mechanics every row of the table above depends on
- [[Features Overview]] — the full measured feature set
- [[Legacy Script Editions]] — the registry-recipe family, from the inside
- [[Security and Privacy]] — why “no shell hooking” is a security property
