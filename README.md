<div align="center">

# ✦ QUASAR

### Your Strategy. Your Universe.

**A modern, customizable automation companion for Tower Defense Simulator and Anime Adventures.**

<a href="https://github.com/swxiity/Quasar-Releases/releases"><img alt="Download QUASAR" src="https://img.shields.io/badge/DOWNLOAD-QUASAR-CEB16B?style=for-the-badge&logo=github&logoColor=white&labelColor=171B19" /></a>
<a href="https://discord.gg/rDFEapjzns"><img alt="Join our Discord" src="https://img.shields.io/badge/JOIN-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=171B19" /></a>

<br />

[![Latest release](https://img.shields.io/github/v/release/swxiity/Quasar-Releases?style=flat-square&color=CEB16B&label=release)](https://github.com/swxiity/Quasar-Releases/releases)
[![Total downloads](https://img.shields.io/github/downloads/swxiity/Quasar-Releases/total?style=flat-square&color=459B7D)](https://github.com/swxiity/Quasar-Releases/releases)
[![GitHub stars](https://img.shields.io/github/stars/swxiity/Quasar-Releases?style=flat-square&color=CEB16B)](https://github.com/swxiity/Quasar-Releases/stargazers)
![Platform](https://img.shields.io/badge/platform-Windows-557CA6?style=flat-square)
![TDS](https://img.shields.io/badge/TDS-BETA-459B7D?style=flat-square)
![AA](https://img.shields.io/badge/AA-ALPHA-CEB16B?style=flat-square)

[Overview](#overview) · [Supported Games](#supported-games) · [TDS](#tower-defense-simulator) · [AA](#anime-adventures) · [Getting Started](#getting-started) · [Roadmap](#roadmap) · [Community](#community)

</div>

---

## Overview

**QUASAR** is an external automation companion for Roblox, currently supporting **Tower Defense Simulator (TDS)** and **Anime Adventures (AA)**. Each game has its own dedicated workspace and strategy engine within a single Windows application.

Create your own strategies, refine them in the visual editor and run them automatically — without being limited to predefined configurations or needing to write code.

> [!NOTE]
> **QUASAR v1.5.1 BETA** introduces Anime Adventures **v0.6.0 ALPHA**, the first public AA release. Both games are available in a single installation. TDS remains in BETA, while AA is at an earlier stage of development.

## Supported Games

| Game | Development status | Availability |
| :--- | :--- | :--- |
| **Tower Defense Simulator** | ![Public BETA](https://img.shields.io/badge/Public-BETA-459B7D?style=flat-square) | Existing supported TDS modes |
| **Anime Adventures** | ![Public ALPHA](https://img.shields.io/badge/Public-ALPHA-CEB16B?style=flat-square) | Summer Event only |

## Tower Defense Simulator

### Features

| System | Experience |
| :--- | :--- |
| 🧭 **Smart Matchmaking** | Automated matchmaking and map selection, with VIP and Non-VIP support. |
| 👁️ **Adaptive Vision** | Visual detection, OCR, adaptive tolerances and action confirmation. |
| 🗺️ **Flexible Pathing** | Built-in and customizable pathing workflows with automatic camera calibration. |
| 🧩 **Strategy Creator** | Create, edit, import and export your own strategies. |
| 🔴 **Guided Record** | Turn gameplay into an editable strategy using dedicated recording controls. |
| 🔁 **Farming Loop** | Automated strategy execution, end-of-match detection and replay. |
| 📊 **Macro Activity** | Live console, farming statistics and activity monitoring. |
| 🔔 **Discord Webhooks** | Receive supported status updates, results and error reports. |
| ✨ **The QUASAR Experience** | Emerald Gold design, Normal and Shiny themes, and an integrated Roblox view. |

<details>
<summary><b>Explore the Strategy Engine</b></summary>

<br />

- Tower placement, upgrades, selling and targeting.
- Standard upgrades and supported alternative upgrade paths.
- Actions before the in-game Ready button is pressed.
- Automatic replay and recovery workflows.
- Strategy import and export using the `.qstrat` format, including associated custom pathing when applicable.

Supported scenarios depend on the selected game mode, map and strategy. Gameplay updates may affect compatibility.

</details>

<details>
<summary><b>Explore the interface</b></summary>

<br />

- Normal and Shiny visual themes.
- Real-time Macro Activity and session statistics.
- Customizable keybinds.
- English and French localization.
- First-launch setup and automatic update workflows.

</details>

### Strategy Creator

<div align="center">

**Create. Refine. Run.**

</div>

Build your own strategies through a visual editor or Quasar Script. Start from scratch, import an existing strategy or record your own gameplay using Guided Record.

| Feature | Description |
| :--- | :--- |
| **Interactive Preview** | Visualize tower placements and double-click a marker to edit it directly. |
| **Action Queue** | Edit placements, upgrades, sales and targeting actions in your strategy. |
| **Linked Coordinates** | Moving a placement automatically updates its associated actions. |
| **Smart Coordinate Fields** | Edit X and Y coordinates quickly without switching fields with the mouse. |
| **Undo / Redo** | Make changes without losing control of your original strategy. |
| **Script Editor** | Edit Quasar Script directly for precise control. |
| **Import / Export** | Save and share strategies using `.qstrat` files. |

The core Strategy Creator is **free**. Optional Premium features are separate from strategy creation.

### Guided Record

Create a strategy by playing TDS with dedicated recording controls, then refine it without recording an entire match again.

1. Open Live Placement and select **Guided Record**.
2. Record your placements, upgrades, targeting changes and tower sales.
3. Finish the recording and review your strategy in the Strategy Creator.
4. Fine-tune placements or action order if needed, save, and run your strategy.

<details>
<summary><b>Quick Placement Controls</b></summary>

<br />

| Default shortcut | Action |
| :--- | :--- |
| `F` | Open placement controls |
| `Ctrl + F` | Quick Place with the selected slot |
| `Ctrl + 1–5` | Change the active Quick Place slot |

Shortcuts can be customized in Settings.

</details>

> [!IMPORTANT]
> **Play & Record** remains an optional experimental Alpha feature. Guided Record is the recommended recording method for reliable strategy creation.

## Anime Adventures

<div align="center">

**A new game. A dedicated engine. The same QUASAR experience.**

</div>

Anime Adventures v0.6.0 ALPHA introduces a dedicated automation workspace designed around AA's own unit placement, upgrades, matchmaking and farming workflows.

### Features

| System | Experience |
| :--- | :--- |
| **Summer Event** | Automated matchmaking and farming with a compatible strategy. |
| **Grid-based Strategy Creator** | Configure unit placements and upgrades using the AA-specific placement grid. |
| **Custom Pathing** | Configure movement routes for supported maps and strategies. |
| **Automatic Replay** | Continue farming after supported match results. |
| **Secret Portal Detection** | Color checks and fuzzy OCR for rare portal reward notifications. |
| **Macro Activity** | Live console, wins, losses and session win rate. |
| **Discord Webhooks** | Status updates, match results with screenshots when available, and dedicated Secret Portal alerts. |
| **Integrated Roblox View** | A dedicated AA workspace with Normal and Shiny themes. |

### Getting Started with AA

1. Select **Anime Adventures** in QUASAR's game selector.
2. Open the **Summer Event** workspace and connect Roblox.
3. Create or import a compatible configuration, enable the placement grid, and save your strategy.
4. Review the game setup and selected strategy before starting with `F1` (default shortcut).

> [!IMPORTANT]
> **Summer Event is the only officially supported AA mode in this Alpha.** A saved, grid-enabled strategy is required to start. Other modes are not yet officially supported. Expect occasional issues, and report them through Discord. Secret Portal detection still needs validation against an actual Secret drop.

## Getting Started

1. Visit the [official releases page](https://github.com/swxiity/Quasar-Releases/releases/latest).
2. Download the Windows application ZIP from **Assets** (not GitHub's automatic source-code archives).
3. Extract the entire ZIP into a folder.
4. Launch `Main.exe`, select your game and follow the first-launch setup before running a strategy.

> [!IMPORTANT]
> When upgrading from v1.4.x, a clean installation is recommended. Back up your strategies, custom pathings and settings first. Only download QUASAR from this official GitHub repository.

<details>
<summary><b>Required TDS keybinds</b></summary>

<br />

Configure the following default controls in TDS, or match the corresponding settings in QUASAR where supported:

| Action | AZERTY | QWERTY |
| :--- | :---: | :---: |
| Upgrade | `E` | `E` |
| Upgrade Bottom Path | `W` | `Z` |
| Sell | `X` | `X` |

Follow the remaining camera and game configuration instructions in your installed build.

</details>

> [!TIP]
> Check the release notes before updating. For installation questions or troubleshooting, join the official Discord community.

<div align="center">

[![Browse releases](https://img.shields.io/badge/Browse_all_releases-CEB16B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swxiity/Quasar-Releases/releases)

</div>

## Roadmap

Anime Adventures is now available in public Alpha, with Summer Event as its initial supported mode. Tower Defense Simulator will continue receiving stability fixes, compatibility updates and quality-of-life improvements.

Planned additions include:

- Further AA stability and Summer Event compatibility improvements.
- Additional Anime Adventures modes after testing and validation.
- Community Hub for discovering and sharing strategies.
- Continued improvements to the dedicated game engines, performance and user experience.

*Roadmap items are planned features, not promises of availability or release dates.*

## Community

Join the official QUASAR Discord for announcements, development updates, feedback, support and discussions about upcoming features.

<div align="center">

<a href="https://discord.gg/rDFEapjzns"><img alt="Join the QUASAR Discord community" src="https://img.shields.io/badge/JOIN_THE_QUASAR_COMMUNITY-5865F2?style=for-the-badge&logo=discord&logoColor=white" /></a>

**[discord.gg/rDFEapjzns](https://discord.gg/rDFEapjzns)**

</div>

<details>
<summary><b>Reporting a bug</b></summary>

<br />

Please include your QUASAR version, AA version if applicable, the selected game, the steps to reproduce the issue, your selected game mode, and relevant console output or screenshots. Remove private information, webhook URLs and credentials before sharing logs.

</details>

## Disclaimer

QUASAR is an independent, unofficial project and is not affiliated with Roblox or the developers of Tower Defense Simulator or Anime Adventures. Use the application only where permitted by applicable platform and game rules. This repository distributes releases; availability of the source code is not implied.

---

<div align="center">

**✦ QUASAR**

*Create. Refine. Run.*

**Your Strategy. Your Universe.**

[Releases](https://github.com/swxiity/Quasar-Releases/releases) · [Discord](https://discord.gg/rDFEapjzns) · [GitHub](https://github.com/swxiity/Quasar-Releases)

</div>
