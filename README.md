
<div align="center">

# Tarkov Arena Cheats

**Animal ESP - Aim Assist - Weapon ESP - Build Overlay - Dungeon Overlay**

</div>

<p align="center">
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/2ceeac23a7af92be6f30ca9e.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/28d18134ecf8e17b6170e412.svg" />
      <img alt="Download Tarkov Arena Cheats" src="https://designreadme.top/assets/28d18134ecf8e17b6170e412.svg" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4f241b832dec354f7bba110f.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" />
    <img alt="Windows 10/11" src="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" height="30" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/f2e5a863f64b579f17fc9589.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" />
    <img alt="C++" src="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" height="30" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Introduction

**Tarkov Arena Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Animal ESP, Aim Assist, Weapon ESP, Build Overlay and Dungeon Overlay in a single process, with a module list that can be trimmed per session.

Tarkov Arena is a round based arena shooter.

The overlay is designed around the actual decision points in Tarkov Arena. Equator and Bay 5 punish players who move without information. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Animal ESP can hide the rest; a player preparing for a session on Air Pit can load a profile that keeps Aim Assist, Weapon ESP and Build Overlay on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module-hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting-diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Tarkov Arena window.
4. Launch Tarkov Arena and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Equator or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 x 1080 | 2560 x 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\\Tarkov-Arena\profiles`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Animal ESP

**Summary:** Wildlife, predator and loot-animal markers.

| Parameter | What it changes |
|---|---|
| `animal_filter` | all, hostile or passive; controls which animals are drawn |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_drops` | on or off; adds a short loot hint |

**Scenarios**
- Working a long angle on Equator.
- Repositioning after a fight on Air Pit.

**Limits**
- Drop hints are approximate and depend on the animal loot table.

**Pairs with:** Resource ESP, Radar Overlay  
**Default hotkey:** `F1`

### 2. Aim Assist

**Summary:** Humanised target tracking with per-weapon strength.

| Parameter | What it changes |
|---|---|
| `smoothing` | 0.1 to 1.0; the tracking curve |
| `range_band` | close, mid or long; the engagement distance |
| `hitbox` | head, neck or chest; the preferred target point |

**Scenarios**
- Working a long angle on Bay 5.
- Repositioning after a fight on Sawmill.

**Limits**
- Does not fire or move the mouse for you; every shot remains manual.

**Pairs with:** Enemy ESP, Recoil Profiles  
**Default hotkey:** `F2`

### 3. Weapon ESP

**Summary:** Dropped weapon and loot highlights with rarity and ammo data.

| Parameter | What it changes |
|---|---|
| `filter` | all, rifles, pistols or SMGs; limits which items are drawn |
| `max_distance` | 5 to 100 metres; the highlight range |
| `show_ammo` | on or off; adds a remaining-ammo readout |

**Scenarios**
- Working a long angle on Air Pit.
- Repositioning after a fight on Chop Shop.

**Limits**
- Ammo counts are only shown when the game exposes them to the client.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F3`

### 4. Build Overlay

**Summary:** Skill, gear and stat summaries for quick build checks.

| Parameter | What it changes |
|---|---|
| `summary_mode` | skills, gear or stats; the panel focus |
| `threshold_alerts` | on or off; highlights unmet stat thresholds |
| `compare_slot` | 1 to 3; the number of saved builds to compare |

**Scenarios**
- Working a long angle on Sawmill.
- Repositioning after a fight on Bowl.

**Limits**
- Build data is read from the local client and may lag after a gear change.

**Pairs with:** Loot ESP, Cooldown Tracker  
**Default hotkey:** `F4`

### 5. Dungeon Overlay

**Summary:** Boss timers, route hints and mechanic reminders.

| Parameter | What it changes |
|---|---|
| `dungeon_profile` | a saved route per dungeon |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |
| `mechanic_hints` | on or off; shows short mechanic reminders |

**Scenarios**
- Working a long angle on Chop Shop.
- Repositioning after a fight on Equator.

**Limits**
- Route and timer data are local profiles; they do not read or modify encounter scripts.

**Pairs with:** Cooldown Tracker, Radar Overlay  
**Default hotkey:** `F5`

### 6. Player ESP

**Summary:** Player and squad outlines with health, distance and gear hints.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 300 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `squad_filter` | all, enemy or team; controls which players are drawn |

**Scenarios**
- Working a long angle on Bowl.
- Repositioning after a fight on Bay 5.

**Limits**
- Only shows players the client is already aware of; it does not reveal players outside the local session.

**Pairs with:** Radar Overlay, Sound ESP  
**Default hotkey:** `F6`

### 7. Resource ESP

**Summary:** Ore, wood, plants and water markers for crafting routes.

| Parameter | What it changes |
|---|---|
| `resource_filter` | ore, wood, plants or water; the tracked types |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_respawn` | on or off; adds a respawn estimate |

**Scenarios**
- Working a long angle on Equator.
- Repositioning after a fight on Air Pit.

**Limits**
- Respawn estimates are approximate and depend on the server spawn rules.

**Pairs with:** Loot ESP, Radar Overlay  
**Default hotkey:** `F7`

### 8. Raid Timer

**Summary:** Raid windows, decay and upkeep timers in one panel.

| Parameter | What it changes |
|---|---|
| `alert_lead` | 0 to 60 minutes; how early the alert appears |
| `show_upkeep` | on or off; adds an upkeep estimate |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |

**Scenarios**
- Working a long angle on Bay 5.
- Repositioning after a fight on Sawmill.

**Limits**
- Timers are based on the server configured rules and may differ on modded servers.

**Pairs with:** Structure ESP, Radar Overlay  
**Default hotkey:** `INSERT`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Animal ESP | World | `F1` | Wildlife, predator and loot-animal markers. |
| Aim Assist | World | `F2` | Humanised target tracking with per-weapon strength. |
| Weapon ESP | World | `F3` | Dropped weapon and loot highlights with rarity and ammo data. |
| Build Overlay | Reference | `F4` | Skill, gear and stat summaries for quick build checks. |
| Dungeon Overlay | Reference | `F5` | Boss timers, route hints and mechanic reminders. |
| Player ESP | Reference | `F6` | Player and squad outlines with health, distance and gear hints. |
| Resource ESP | Reference | `F7` | Ore, wood, plants and water markers for crafting routes. |
| Raid Timer | Reference | `INSERT` | Raid windows, decay and upkeep timers in one panel. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\\Tarkov-Arena` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Tarkov Arena modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Equator** | primary rotation. Modules: Animal ESP, Aim Assist, Weapon ESP. |
| **Bay 5** | secondary rotation. Modules: Animal ESP, Aim Assist, Weapon ESP, Build Overlay. |
| **Air Pit** | contested area. Modules: Animal ESP, Aim Assist, Weapon ESP, Build Overlay, Dungeon Overlay. |
| **Sawmill** | long session. Modules: Animal ESP, Aim Assist, Weapon ESP. |

Map coverage includes Equator, Bay 5, Air Pit, Sawmill, Chop Shop, Bowl. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Tarkov Arena is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Rifleman** | Animal ESP, Aim Assist | Keeps Animal ESP and Aim Assist visible for the role core decisions. |
| **SMG** | Aim Assist, Weapon ESP | Keeps Aim Assist and Weapon ESP visible for the role core decisions. |
| **Sniper** | Weapon ESP, Build Overlay | Keeps Weapon ESP and Build Overlay visible for the role core decisions. |
| **Support** | Build Overlay, Dungeon Overlay | Keeps Build Overlay and Dungeon Overlay visible for the role core decisions. |
| **Anchor** | Dungeon Overlay, Animal ESP | Keeps Dungeon Overlay and Animal ESP visible for the role core decisions. |

### Terminology used in this document

- **round** — a core concept in Tarkov Arena
- **loadout** — a core concept in Tarkov Arena
- **class** — a core concept in Tarkov Arena
- **armour** — a core concept in Tarkov Arena
- **boost** — a core concept in Tarkov Arena
- **score** — a core concept in Tarkov Arena

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%\\Tarkov-Arena` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\\Tarkov-Arena\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Tarkov Arena Cheats?**

It is a Windows desktop overlay that adds optional information panels to Tarkov Arena. The panel includes Animal ESP, Aim Assist, Weapon ESP, Build Overlay, Dungeon Overlay, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is END by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\\Tarkov-Arena\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Changelog

- **v4.2** — refreshed module templates for Tarkov Arena, added per-mode profiles and aligned the radar editor with the current map list.
- **v4.2 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with animal esp, aim assist and weapon esp.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## SEO Keywords

Tarkov Arena Cheats, cheats for Tarkov Arena, Tarkov Arena scripts, Tarkov Arena cheat panel, Tarkov Arena ESP, Tarkov Arena radar, Tarkov Arena overlay, Tarkov Arena Windows tool, Tarkov Arena admin panel, Tarkov Arena hotkey panel, Tarkov Arena config, Tarkov Arena tracker, Equator Cheats, Bay 5 ESP, Air Pit radar, Tarkov Arena Equator, Tarkov Arena Sawmill, Tarkov Arena 2026

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4185399383a8ec428fa18d66.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/53d264a1c9cfdae7a0be0b27.svg" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Tarkov Arena, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
