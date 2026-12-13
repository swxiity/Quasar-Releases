<div align="center">

# ✦ QUASAR

### Your Strategy. Your Universe.

**A customizable Roblox automation companion for Tower Defense Simulator and Anime Adventures.**

<a href="https://github.com/swxiity/Quasar-Releases/releases/latest"><img alt="Download QUASAR" src="https://img.shields.io/badge/DOWNLOAD-QUASAR-459B7D?style=for-the-badge&logo=github&logoColor=white&labelColor=171B19" /></a>
<a href="https://discord.gg/rDFEapjzns"><img alt="Join our Discord" src="https://img.shields.io/badge/JOIN-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=171B19" /></a>

<br />

[![Latest release](https://img.shields.io/github/v/release/swxiity/Quasar-Releases?style=flat-square&color=459B7D&label=release)](https://github.com/swxiity/Quasar-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/swxiity/Quasar-Releases/total?style=flat-square&color=459B7D)](https://github.com/swxiity/Quasar-Releases/releases)
[![Stars](https://img.shields.io/github/stars/swxiity/Quasar-Releases?style=flat-square&color=CEB16B)](https://github.com/swxiity/Quasar-Releases/stargazers)
![Windows](https://img.shields.io/badge/platform-Windows-557CA6?style=flat-square)
![QUASAR](https://img.shields.io/badge/QUASAR-2.3.3_BETA-459B7D?style=flat-square)
![Anime Adventures](https://img.shields.io/badge/AA-0.13.1_BETA-CEB16B?style=flat-square)

[Overview](#overview) · [Games](#supported-games) · [Free vs Premium](#free-vs-premium) · [TDS](#tower-defense-simulator) · [AA](#anime-adventures) · [Installation](#installation) · [FAQ](#frequently-asked-questions) · [Community](#community)

</div>

---

## Overview

**QUASAR** brings dedicated automation workspaces for **Tower Defense Simulator (TDS)** and **Anime Adventures (AA)** together in one Windows application. Each game has its own engine, settings and strategy workflow.

Build and refine strategies, configure pathing and placements, track farming activity, and automate supported in-game tasks. QUASAR also includes Discord account linking, optional Premium access for selected AA features, and **Normal / Shiny** interface themes.

> [!NOTE]
> **This README covers QUASAR v2.3.3 BETA.** The Anime Adventures engine is **v0.13.1 BETA**. Features are actively developed; supported maps and workflows can change when Roblox games update.

## Supported Games

| Game | Status | Access |
| :--- | :--- | :--- |
| **Tower Defense Simulator** | Public BETA | **Free** — all currently supported TDS modes and core features |
| **Anime Adventures** | Public BETA | Free core modes and tools, with selected Premium modes and automation features |

## Free vs Premium

You can use QUASAR without purchasing Premium. **Premium expands Anime Adventures functionality**; it is not required for the currently supported TDS features.

### Anime Adventures game modes

| Mode | Free | Premium |
| :--- | :---: | :---: |
| Summer Event | ✓ | ✓ |
| Portals | ✓ | ✓ |
| Misty Event | ✓ | ✓ |
| Shibuya Infinite | ✓ | ✓ |
| Custom Mode | ✓ | ✓ |
| Artifact — basic automation | ✓ | ✓ |
| Dungeons | — | ✓ |
| Infinity Castle | — | ✓ |
| Misty Tower | — | ✓ |

### Features

| Feature | Free | Premium |
| :--- | :---: | :---: |
| TDS Strategy Creator and supported automation | ✓ | ✓ |
| AA unit configuration, placement grids and upgrades | ✓ | ✓ |
| Standard and custom pathing for supported AA maps | ✓ | ✓ |
| Strategy/configuration import and export | ✓ | ✓ |
| Match replay, activity tracking and supported webhooks | ✓ | ✓ |
| Artifact basic farming | ✓ | ✓ |
| Artifact automatic grade checking and cleanup | — | ✓ |
| Q-Ability / Auto Ability for supported units | — | ✓ |
| Q-Routine Builder (visual automation workflows) | — | ✓ |
| Half-Hourly and Daily Challenge automation through Q-Routine | — | ✓ |

> [!IMPORTANT]
> A listed feature may still require a compatible strategy, map, game version or setup. **Premium does not guarantee uninterrupted farming or immunity from game moderation.**

### Premium plans

| Plan | Price | Billing |
| :--- | ---: | :--- |
| **Premium Monthly** | **€5.99 / month** | Recurring subscription until cancelled |
| **Premium Lifetime** | **€19.99** | One-time payment; access for the operational lifetime of the QUASAR service |

Both plans unlock the **same Premium features**.

- Purchase through the **QUASAR Discord purchase panel**. Stripe processes the payment securely, and the license is linked to your Discord account.
- Use **My License** to check your membership and **Manage Subscription** to manage recurring billing.
- Monthly subscriptions normally remain usable until the end of the paid period when cancelled. **Buying Lifetime does not automatically cancel an existing Monthly subscription.**
- QUASAR uses one linked device per license, with a standard **7-day HWID reset cooldown**. Contact support if you need help with account or device access.

> [!TIP]
> If a payment succeeds but your Premium access or Discord Buyer role does not appear, contact support in the official Discord. Do not share full payment-card details.

## Tower Defense Simulator

All currently available TDS modes and core strategy features are **free**.

### Core features

| System | What it does |
| :--- | :--- |
| **Matchmaking** | Automates supported map and mode selection, including VIP and non-VIP workflows. |
| **Vision & OCR** | Detects relevant on-screen elements and confirms supported actions. |
| **Pathing & camera** | Uses configured routes and automatic camera calibration where supported. |
| **Strategy Creator** | Creates and edits tower placements, upgrades, targeting and sell actions. |
| **Guided Record** | Records gameplay actions for subsequent editing in the strategy workspace. |
| **Farming loop** | Runs strategies and handles supported match-end and replay transitions. |
| **Macro Activity** | Shows progress, logs, status and farming statistics. |
| **Discord webhooks** | Sends configurable activity or result notifications. |

<details>
<summary><b>Strategy Creator details</b></summary>

<br />

- Visual placement preview and action editing.
- Linked coordinates: moving a placement can update related actions.
- Upgrade paths, selling, targeting and supported pre-Ready actions.
- Import and export in the `.qstrat` format, including custom pathing where supported.
- Direct strategy editing, configurable keybinds and supported undo/redo workflows.

**Guided Record** is the recommended recording workflow. **Play & Record** remains an optional experimental Alpha feature.

Default Guided Record quick-placement controls (customizable in Settings):

| Shortcut | Action |
| :--- | :--- |
| `F` | Open placement controls |
| `Ctrl + F` | Quick Place with selected slot |
| `Ctrl + 1–5` | Change active Quick Place slot |

</details>

## Anime Adventures

**AA v0.13.1 BETA** uses a dedicated strategy, pathing, camera and placement engine rather than sharing TDS automation logic.

### Free automation

- **Summer Event:** supported matchmaking and repeated farming.
- **Portals:** portal automation and supported reward/portal detection.
- **Misty Event:** event automation with supported variations.
- **Shibuya Infinite:** automation with a compatible strategy.
- **Custom Mode:** configurable runs for supported custom workflows.
- **Artifact (basic):** core artifact stage automation, without Premium grade automation.

### Premium automation

- **Dungeons:** multi-room dungeon automation, including supported room, chest and shop workflows.
- **Infinity Castle:** repeated supported castle stages.
- **Misty Tower:** supported tower farming.
- **Auto Artifact:** automatic grade inspection and supported cleanup options.
- **Q-Ability:** supported unit-ability automation, configured per unit.
- **Q-Routine Builder:** build multi-step farming routines using run blocks, conditions and loops; includes challenge automation and transitions between supported AA modes.

### AA strategy tools

| System | Description |
| :--- | :--- |
| **Grid-based placement** | Configure placements and upgrades for a selected map. |
| **Map-specific configurations** | Use the appropriate grid and strategy for the active map. |
| **Standard / Custom pathing** | Configure and save supported movement routes. |
| **Unit configuration** | Manage units and supported card priorities and ability settings. |
| **Import / Export** | Share compatible configurations using `.qaa` files. |
| **Match results & activity** | Track runs, wins, losses and supported webhook notifications. |

Supported modes require an appropriate saved configuration. Some maps and routes may need adjustment after in-game updates.

## Installation

1. Open the **[official GitHub releases page](https://github.com/swxiity/Quasar-Releases/releases/latest)**.
2. Download **`Quasar-vX.Y.Z-Windows.zip`** from the release **Assets** section. Do not download GitHub's automatically generated source-code archive.
3. Extract the full ZIP to a folder of your choice.
4. Launch **`Main.exe`** and complete the initial configuration.
5. Select **TDS** or **Anime Adventures**, configure the relevant in-game controls and prepare a compatible strategy before starting.

> [!TIP]
> Back up strategies, pathing and settings before major updates. See each release's notes for version-specific upgrade instructions.

### About release signatures

Official GitHub releases may provide two related assets:

| Asset | Purpose |
| :--- | :--- |
| `Quasar-vX.Y.Z-Windows.zip` | The application archive for Windows users. |
| `Quasar-vX.Y.Z-Windows.zip.sig` | Its detached cryptographic signature, used by the signed update verification workflow. |

For **manual installation**, users normally download the ZIP. Keep the corresponding `.sig` asset available with official releases for supported update verification.

### TDS controls

QUASAR supports configurable controls. Common defaults include:

| Action | AZERTY | QWERTY |
| :--- | :---: | :---: |
| Upgrade | `E` | `E` |
| Upgrade bottom path | `W` | `Z` |
| Sell | `X` | `X` |

Match any other required controls to the configuration shown in your installed build.

## Frequently Asked Questions

<details>
<summary><b>Is QUASAR free?</b></summary>

Yes. All currently supported TDS features and several AA modes can be used without Premium. Certain advanced AA modes and automation tools require a Premium license.

</details>

<details>
<summary><b>Do Monthly and Lifetime have different features?</b></summary>

No. They provide the same Premium features. Monthly renews until cancelled; Lifetime is a one-time purchase granting access for the operational lifetime of the service.

</details>

<details>
<summary><b>Do I need Discord?</b></summary>

Discord is used to link your QUASAR account, purchase Premium and manage your license. Join the official server if you need help with a purchase or device reset.

</details>

<details>
<summary><b>Will every Roblox update be supported immediately?</b></summary>

No. QUASAR depends on game interfaces and supported paths. An update may require adjustments before some automation works again.

</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open a support request on Discord. Include the QUASAR version, the selected game and mode, a short reproduction sequence and relevant screenshots or logs. **Remove tokens, webhook URLs and personal information** before posting.

</details>

## Roadmap

QUASAR is in active BETA development. Current priorities include reliability, UI polish and more reliable recovery after game or application state changes.

Planned or ongoing work includes:

- Further stability and compatibility improvements for the TDS and AA engines.
- More supported AA maps, modes and strategy workflows.
- Improvements to Q-Routine and Q-Ability based on supported in-game behavior.
- Quality-of-life improvements for backup restoration, navigation and match recovery.
- Community features for discovering and sharing compatible strategies.

*Roadmap items are not guaranteed features or release dates.*

## Community

For downloads, announcements, support, feedback and Premium questions, join the official QUASAR Discord.

<div align="center">

<a href="https://discord.gg/rDFEapjzns"><img alt="Join the QUASAR community" src="https://img.shields.io/badge/JOIN_THE_COMMUNITY-459B7D?style=for-the-badge&logo=discord&logoColor=white&labelColor=171B19" /></a>

**[discord.gg/rDFEapjzns](https://discord.gg/rDFEapjzns)**

</div>

## Disclaimer

QUASAR is an independent, unofficial project. It is not affiliated with, sponsored by or endorsed by Roblox Corporation or the developers of Tower Defense Simulator or Anime Adventures. Use QUASAR in accordance with applicable laws and third-party platform/game rules. Third-party automation can lead to account restrictions or other enforcement actions. This repository distributes compiled releases; it does not imply public availability of QUASAR's source code.

---

<div align="center">

**✦ QUASAR**

*Create. Refine. Run.*

**Your Strategy. Your Universe.**

[Releases](https://github.com/swxiity/Quasar-Releases/releases) · [Discord](https://discord.gg/rDFEapjzns) · [GitHub](https://github.com/swxiity/Quasar-Releases)

</div>
