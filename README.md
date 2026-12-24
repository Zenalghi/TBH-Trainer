<div align="center">

# 🛡️ TBH Trainer — TaskBar Hero

**Standalone Native x64 Desktop Trainer & Automation Suite for *TaskBar Hero***

[![Latest Release](https://img.shields.io/github/v/release/Zenalghi/TBH-Trainer?style=for-the-badge&logo=github&label=Latest&color=38BDF8)](https://github.com/Zenalghi/TBH-Trainer/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#requirements)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.x%20WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](#architecture--security)
[![Engine](https://img.shields.io/badge/Engine-Native%20Win32%20%2B%20x64%20Hooks-10B981?style=for-the-badge)](#architecture--security)
[![Payload](https://img.shields.io/badge/Vault-AES--256--CBC%20%2B%20GZip-F59E0B?style=for-the-badge&logo=letsencrypt&logoColor=white)](#modular-builder--security)
[![Themes](https://img.shields.io/badge/UI%20Themes-9%20Built--in%20%2B%20Live%20Switch-A78BFA?style=for-the-badge)](#ui-themes--customization)
[![Downloads](https://img.shields.io/github/downloads/Zenalghi/TBH-Trainer/total?style=for-the-badge&logo=github&label=Downloads&color=EF4444)](https://github.com/Zenalghi/TBH-Trainer/releases)

*Zero-dependency standalone `.exe` built with WPF and a native Win32 memory engine — featuring real-time HP telemetry, AOB-resilient x64 hooks, smart QoL automation, and live theme switching.*

</div>

---

## 📸 Preview

<div align="center">
  <img src="assets/trainer-verified.jpg" alt="TBH Trainer running alongside TaskBar Hero" width="100%" />
  <br />
  <sub><b>TBH Trainer</b> running alongside <i>TaskBar Hero</i> — live Hero/Enemy HP telemetry, preset bar, feature tabs, and the Midnight Slate theme.</sub>
  <br /><br />
  <img src="assets/Access-verify-trainer.png" alt="TBH Trainer Access Verification dialog" width="100%" />
  <br />
  <sub><b>Access Verification</b> — HWID-locked license: enter an Access Key or send an access request.</sub>
  <br /><br />
  🎬 <a href="assets/Preview_TBHTrainer.mp4"><b>Watch the demo video</b></a>
</div>

---

## ✨ Core Highlights

| Capability | Description |
| :--- | :--- |
| **🔌 Zero-Dependency Native Engine** | Single self-contained `x64` executable using WPF + direct Win32 process APIs — no Cheat Engine or external runtime installer required. |
| **🎯 Auto-Attach & Hook Adoption** | Automatically detects `TaskBarHero.exe`, resolves `GameAssembly.dll` + AOB patterns with caching, and safely adopts existing hooks on re-attach. |
| **📊 Live Telemetry & Search** | Real-time **Hero HP** and **Target Enemy HP** progress bars (500ms polling), live hook/debug counters, and instant **Search Filter** by cheat name or ID. |
| **🔑 HWID-Locked Access** | On first launch an **Access Verification** dialog shows your PC's HWID (`Copy HWID`). Enter an **Access Key** and click *Verify & Open Trainer*, or send an access request (name + optional note) to the admin. UI language switchable (`EN`). |
| **💾 Presets** | **Auto-Enable Preset on Attach** with `Save Preset` / `Apply Preset` restores your favourite cheats automatically when the game attaches. |
| **🔗 Dependency-Aware Activation** | Automatically enables required parent/master hooks when toggling child options, and safely restores all patched bytes via **Restore All**. |
| **🎨 9 Curated Themes + Live Switcher** | Includes 7 dark & 2 light themes with persistent user preferences (`%LocalAppData%\TBHTrainer\theme.txt`), or locked single-theme builds. |
| **🔐 Modular Builder & Encrypted Vault** | Interactive CLI tree customizer compiles only selected features into a stripped binary with per-build **GZip + AES-256-CBC** encrypted payloads. |

---

## 🧩 Detailed Trainer Features

> [!NOTE]
> **Public Tester Release Notice:** Builds published in the [**Releases**](https://github.com/Zenalghi/TBH-Trainer/releases) tab may include only a curated subset of verified features. The exact feature list, supported game version, and changelog for each build are in that release's notes. The full catalog below describes all modules the trainer supports.

### ⚙️ Header & Core Controls

- **`Hero Ptr Hook [19]`** — Master Hero pointer hook in the top bar; exposes live Hero stats and serves as the foundation for Hero telemetry.
- **`EN`** — Language toggle.
- **Preset Bar** — `Auto-Enable Preset on Attach`, `Save Preset`, `Apply Preset`.
- **Tabs** — `Combat & Survival`, `Economy & Progression`, `Automation & QoL`, `Unlockers`, `System & Visuals`, `Untested`.
- **Status Bar** — Last action line, `Copy Line`, `Log (n)`, license info, active theme, and detected game version.
- **`Theme`** — Opens the live theme selector dialog *(available when compiled in `Allow User Theme Switch` mode)*.
- **`Re-Attach`** — Manually rescans and re-attaches to `TaskBarHero.exe` (useful after restarting the game).
- **`Restore All`** — Safely disables every active hook and restores all modified game memory back to original vanilla bytes.
- **Telemetry Strip** — Displays real-time **HERO HP**, **TARGET ENEMY HP**, and an instant **`Filter cheats by name...`** filter bar.

---

### 1. ⚔️ Combat & Hero

<details open>
<summary><b>Hero Survival, Speed & Protection</b> — Survivability, cooldowns, summons, movement, and guard bypass</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Infinite Hero HP** | `Toggle` | Enables godmode and exposes live Hero HP pointers for the telemetry meter. |
| **Zero Skill Cooldown (Hero Only)** | `Toggle` | Removes skill cooldown delays exclusively for your Hero without affecting enemies. |
| **Unlimited Summons (Crossbow Turret & Flame Hydra)** | `Toggle` | Removes summon count restrictions for Crossbow Turrets and Flame Hydras. |
| **Move Speed Multiplier** | `Toggle + Float` | Scales Hero movement speed with a customizable multiplier (default hint: `2.0`). |
| **Set Min Atk Speed** | `Toggle + Float` | Enforces a minimum attack speed multiplier (default hint: `5.0`). |
| **Anti-Cheat & Speedhack Guard Bypass** | `Toggle` | Bypasses internal game speedhack and anti-cheat guard checks. |

</details>

<details>
<summary><b>Monster Cheat & Damage Control</b> — Enemy HP locking, damage scaling, and instant kill</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Monster Cheat (Master Hook)** | `Master Toggle` | Core enemy hook required for the sub-options below (also feeds Target Enemy HP telemetry). |
| **Monster Full HP** | `Toggle` | Keeps monster HP full (useful for testing DPS or builds). |
| **Monster Damage Multiplier** | `Toggle + Float` | Scales incoming/dealt monster damage calculations (default hint: `10.0`). |
| **Instant Kill** | `Toggle` | Eliminates enemies on hit. |

</details>

<details>
<summary><b>Guaranteed 100% Crit & Crit Flood</b> — Force Hero critical hits and suppress enemy crits</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Guaranteed 100% Crit (Enable Hook)** | `Master Toggle` | Master hook for critical hit manipulation. |
| **Hero Always 100% Crit** | `Dropdown` | Forces every Hero attack to land as a critical hit (`Disabled` / `Enabled`). |
| **Hero Extra Crit Dmg Multiplier** | `Float` | Adds a configurable extra critical damage multiplier (default hint: `1.0`). |
| **Disable Monster & Boss Crits** | `Dropdown` | Prevents monsters and bosses from landing critical hits (`Allow` / `Disable`). |
| **[Info] Live Forced Hero Crits** | `Read-Only` | Live counter tracking how many forced critical hits have been triggered. |

</details>

<details>
<summary><b>Fast Hero Revive Cooldown (All Heroes)</b> — Speed up, cap, or eliminate hero revive timers</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Fast Hero Revive Cooldown (All Heroes)** | `Master Toggle` | Enables revive cooldown modification across all heroes. |
| **Revive Mode** | `Dropdown` | `0: Speed Multiplier` • `1: Fixed Cooldown Cap (Seconds)` • `2: Instant Revive (0s)` |
| **Cooldown Speed Multiplier** | `Float` | Multiplier for revive timer decay (default: `10.0x`). |
| **Fixed Cooldown Cap (Seconds)** | `Float` | Maximum allowed revive duration in seconds when using Mode `1` (default: `5.0s`). |
| **[Info] Live Cooldown Remaining (s)** | `Read-Only` | Displays real-time remaining revive cooldown in seconds. |
| **[Debug] Live Revive Tick Hits** | `Read-Only` | Live diagnostic hit counter for the revive hook. |

</details>

---

### 2. 💰 Economy & Unlocks

<details>
<summary><b>Account & Inventory Unlocks</b> — Stash tabs, skins, pets, heroes, and material stash</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Unlock All Stash Slots, 7 Stash Tabs & Inventory Slots** | `Toggle` | Expands and unlocks all inventory slots and all 7 normal stash pages. |
| **Unlock All Outfits / Skins** | `Toggle` | Unlocks character outfits and cosmetic skins. |
| **Unlock All Pets (+ Passive Stat Bonuses)** | `Toggle` | Unlocks all pets along with their passive stat bonuses. |
| **Unlock All Heroes (Including DLC Heroes)** | `Toggle` | Grants access to all playable heroes, including DLC characters. |
| **Unlock Material Stash (Caution if Not Owned)** | `Toggle` | Unlocks the Material Stash tab *(use cautiously on accounts that do not own it)*. |

</details>

<details>
<summary><b>Money Cheat</b> — Multipliers, flat increases, kill-based setter, and rune-based methods</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Money Cheat (Master Hook)** | `Master Toggle` | Core currency hook required for all money options. |
| **Money Cheat State** | `Dropdown` | `0: Disable` • `1: Multiplier` • `2: Increase` |
| **Money Multiplier** | `Integer` | Multiplies gained currency (default hint: `10`). |
| **Increase Money** | `Integer` | Adds a flat bonus to currency gains (default hint: `1000`). |
| **Money Setter By Killing** | `Toggle + Int` | Sets currency to a target value upon killing an enemy (default hint: `999999`). |
| **Money Cheat (Use Rune)** | `Toggle` | Secondary hook triggered when using a Rune. |
| **Money Set (Use Rune)** | `Toggle + Int` | Sets money to a specific value on Rune use (default hint: `999999`). |
| **Infinite Money (Use Rune)** | `Toggle` | Locks/grants unlimited money via the Rune trigger. |

</details>

<details>
<summary><b>EXP, Skill Multiplier & Skill Points</b> — Leveling speed and skill point control</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **EXP Multiplier** | `Toggle + Float` | Multiplies experience points gained (default hint: `5.0`). |
| **Skill Multiplier** | `Toggle + Float` | Multiplies skill quantity/gain scaling (default hint: `5.0`). |
| **Skill Point Cheat (Master)** | `Master Toggle` | Master hook for Skill Point overrides. |
| **Skill Setter** | `Toggle + Int` | Sets Skill Points to a specific amount (default hint: `99`). |
| **Infinite Skill Points** | `Toggle` | Prevents Skill Points from depleting when upgrading skills. |

</details>

<details>
<summary><b>Contamination</b> — Capacity clamping, cooldown bypass, and drain freeze</summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| **Infinite Contamination** | `Master Toggle` | Master hook for Contamination management. |
| **Clamp Read >= Minimum** | `Dropdown` | Ensures read Contamination never drops below your configured minimum. |
| **Use Max Capacity if Higher** | `Dropdown` | Automatically uses max capacity if it exceeds the target value. |
| **Minimum / Target Contamination Value** | `Integer` | Target Contamination floor value. |
| **Block Server Decrease / Lock Stored** | `Dropdown` | Blocks server-side reductions and locks stored Contamination. |
| **Bypass Entry Cooldown** | `Dropdown` | Removes entry cooldown restrictions. |
| **Freeze Stage Drain** | `Dropdown` | Stops Contamination from draining during stage runs. |
| **[Debug] Live Hook Hits** | `Read-Only` | Live execution counter for the Contamination hook. |

</details>

---

### 3. 🤖 Automation

<details>
<summary><b>Fast Wave & Stage Transition</b> — Skip delays, control slow-mo timescale, and pull enemy spawns closer</summary>

- **Master Toggle:** `Fast Wave & Stage Transition (Master)`
- **Speed Presets (`0x Instant/Skip`, `1x Vanilla`, `2x`, `3x`, `5x`, `10x`, `20x`)** for:
  - `Inter-Wave Delay Speed` *(vanilla: 0.80s)*
  - `Formation Reorganize Speed` *(vanilla: 0.80s)*
  - `Hero Activation Speed` *(vanilla: 0.45s)*
  - `Stage Transition Delay Speed` *(vanilla: 4.25s)*
  - `Stage Clear Sequence Speed` & `Boss Kill Sequence Speed`
  - `Stage Clear UI Speed` & `Stage Enter UI Speed`
- **Slow-Motion TimeScale:** Switch between `0.2` (Game Default), `0.5` (Half Speed), `1.0` (No Slow-Mo), or `2.0` (Fast Forward).
- **Closer Enemy Spawn (`[Spawn Distance]`):** Toggleable custom X-coordinates for `Normal Spawn X` *(vanilla: `-32.5`)* and `Boss Spawn X` *(vanilla: `-40.75`)*.

</details>

<details>
<summary><b>Fast Auto-Open Chest Speed</b> — Instant chest timers across Normal, Plaguelands, and Event stages</summary>

- **Master Toggle:** `Fast Auto-Open Chest Speed (Master)`
- **Configurable Open Times (seconds)** for:
  - Normal Stage: `Normal Chest` *(vanilla: 5.0+)*, `Stage Boss Chest` *(10.0+)*, `Act Boss Chest` *(15.0+)*
  - Plaguelands: `Normal Chest`, `Stage Boss Chest`, `Act Boss Chest`
  - Event Stage: `Normal Chest`, `Boss Chest`
  - `Open Box Animation Delay (s)` *(vanilla: 0.70s)*
- **Force Unlock Auto-Open All Chests:** Overrides auto-open lock conditions so all chest tiers open automatically.

</details>

<details>
<summary><b>Smart Auto-Stash & Auto-Sort</b> — Automated loot stashing & cross-page rarity sorting</summary>

- **Master Toggle:** `Smart Auto-Stash & Auto-Sort (Master)`
- **Cross-Page Rarity Sorting:** `Auto-Sort Stash Across Pages (Rarity High -> Low)`, `Sort Items Button Mode` (single page vs. all pages `1..MaxTab`), and `Auto-Sort Locked Items Handling` (keep locked items pinned safely or sort them too).
- **Tab & Page Behavior:** `Max Normal Stash Tab Limit` (`4..7`), `Auto-Switch Stash UI Tab`, `Always Start Filling From Stash 1`, and `Include Material Stash`.
- **Smart Triggers & Safety:** `Auto-Stash on Chest Open / New Item`, `Delay After New Item (Frames)` (`1` to `60`), `Pause Auto-Stash while Cube UI Open`, plus optional `Periodic Background Sweep` (`30` to `180` frames).

</details>

<details>
<summary><b>Auto-Synthesis Cube</b> — Full hands-free 9-item Cube crafting loop</summary>

- **Master Toggle:** `Auto-Synthesis Cube (Master)`
- **Full Crafting Loop Controls:**
  - `Auto-Fill 9 Items Automatically`
  - `Auto-Trigger Synthesis (Combine at 9/9)`
  - `Auto-Undo / Clear Cube After Combine`
  - `Auto-Stash Result After Undo` (moves synthesized results straight to Stash `1..Max`)
  - `Auto-Cycle 5 Categories` (loops through all 5 synthesis categories)
- **Safety & Speed:** `Require Cube UI Window Open` (or run in background) and `Synthesis Step Speed (Frames)` from `5` *(Ultra Fast ~0.08s)* to `60` *(Slow ~1.0s)*.

</details>

---

### 4. 🎮 Toys & Experimental

<details>
<summary><b>Fun, Camera & Desktop Toys</b> — Free camera zoom, window scale unlocker, giant/tiny units, and no screen shake</summary>

- **Free Camera Zoom (Ortho Size):** Supports `Original`, `Multiplier` (`>1` zoom out / `<1` zoom in), and `Custom Fixed Ortho`, with live `[Info] Vanilla Ortho Size` readout.
- **Custom Taskbar Window Scale Unlocker:** Removes preset scale limits for the taskbar game window.
- **Giant / Tiny Unit Scale:** Independent scale multipliers for **Hero**, **Monster & Boss**, and **Pet** units.
- **Disable Screen Shake:** Eliminates camera shake effects during combat.

</details>

<details>
<summary><b>Cube, Armor & Untested / Experimental</b> — Cube EXP, minimum armor, and experimental hooks</summary>

- **Cube EXP Multiplier** (`Toggle + Float`) & **Set Cube EXP** (`Toggle + Float`).
- **Set Min Armor** (`Toggle + Float`).
- **Experimental Group (Master):** Contains experimental toggles including `Easy Drop Cooldown all Item??`, `Max Drop rate???`, `Max Cube Lv`, and `Full HP (Experimental)`.

</details>

---

### 5. 📦 Chest Modifier (Offline)

<details>
<summary><b>Chest Item Grade & Level Modifier (Experimental / Offline Only)</b> — Customize chest drop rarity and item level</summary>

- **Master Toggle:** `Chest Item Grade & Level Modifier (Master)` *(requires Experimental Group)*.
- **Equipment Grade & Level Overrides:**
  - `Equipment Grade Mode`: `Off` • `Minimum (Upgrade if Lower)` • `Exact Target`
  - `Equipment Target Grade`: 10 tiers from `Common` (0) up to `Cosmic` (9)
  - `Equipment Level Mode`: `Off` • `Minimum Level` • `Exact Target Level` (`Lv.1` up to `Lv.90`)
- **Material / Gem / Rune Overrides:** Independent `Grade Mode` and `Target Grade` (`Common` -> `Cosmic`).
- **Granular Per-Chest Filters (7 Toggles):** Enable or keep vanilla independently for:
  1. `Normal Stage - Normal Chest`
  2. `Normal Stage - Stage Boss Chest`
  3. `Normal Stage - Act Boss Chest`
  4. `Plaguelands - Normal Chest`
  5. `Plaguelands - Stage Boss Chest`
  6. `Plaguelands - Act Boss Chest`
  7. `Event Stage - All Chests`

</details>

---

## 🎨 UI Themes & Customization

The trainer ships with **9 hand-crafted color palettes** (7 Dark, 2 Light). When built with **Allow User Theme Switch**, clicking **`Theme`** in the header lets you preview and switch themes in real time, saving your preference automatically to `%LocalAppData%\TBHTrainer\theme.txt`.

| # | Theme Name | Mode | Palette Overview |
| :-: | :--- | :---: | :--- |
| 1 | **OLED Midnight** | 🌙 Dark | Pure black (`#0D0D0D`) with Neon Mint & Sky Blue |
| 2 | **Classic Wood** | 🌙 Dark | Warm walnut (`#221E1B`) with Amber Gold accents |
| 3 | **Nordic Frost** | ☀️ Light | Crisp light ice (`#EEF3F8`) with Arctic Blue |
| 4 | **Dracula Neon** | 🌙 Dark | Dracula dark (`#191A24`) with Cyan & Neon Purple |
| 5 | **Abyssal Cyan A** | 🌙 Dark | Deep obsidian (`#060A0B`) with Electric Cyan (`#1ECAD6`) |
| 6 | **Abyssal Cyan B** | 🌙 Dark | Monochrome deep-sea cyan scale (`#001C1C` → `#80C5C5`) |
| 7 | **Warm Parchment** | ☀️ Light | Warm paper (`#F4EFE6`) with Amber & Teal |
| 8 | **Midnight Slate** | 🌙 Dark | Signature slate blue (`#0B1120`) with Sky Blue *(Default)* |
| 9 | **Standard Dark** | 🌙 Dark | Neutral charcoal (`#181818`) with Royal Blue |

---

## 🛠️ Modular Builder & Security Architecture

The trainer binary is produced by a custom PowerShell + `csc.exe` (`.NET Framework 4.x x64`) build pipeline (`build.ps1`) featuring:

1. **Interactive Console Feature Tree (Step 1/2)**
   - Browse the full `Tab → Section Card → Feature Item` hierarchy in the terminal (`Space` toggle, `E`/`C` expand/collapse all, `A`/`N` select all/none) and persist choices in `build_selection.json`.
   - Automatically resolves and bundles required parent dependencies (`ParentChain`) and live HP telemetry pointers, stripping unselected cheats from the final binary.
2. **Interactive Theme Selector (Step 2/2)**
   - Lock the compiled `.exe` to any of the 9 themes, or choose **`Allow User Theme Switch`** (`0`) to embed the live theme switcher.
   - Supports non-interactive flags for automation: `-All`, `-Quick`, `-Theme <id>`, and `-OutExe <path>`.
3. **GZip + AES-256-CBC Payload Vault**
   - Selected feature payloads and active UI IDs are compressed with `GZipStream` and encrypted with per-build random 256-bit `AES-CBC` keys + random 16-byte IVs, with build keys XOR-masked at compile time and wiped from memory after decryption.

---

## 🚀 Getting Started (Tester Release)

### Requirements
- **OS:** Windows 10 / 11 (64-bit)
- **Runtime:** .NET Framework 4.x *(built into Windows 10/11)*
- **Target Game:** *TaskBar Hero* (`TaskBarHero.exe`)

### How to Use
1. Download the `.exe` from the [**Latest Release**](https://github.com/Zenalghi/TBH-Trainer/releases/latest) (older versions: [all releases](https://github.com/Zenalghi/TBH-Trainer/releases)). Check the release notes for the supported *TaskBar Hero* version.
2. Launch **TaskBar Hero** (`TaskBarHero.exe`).
3. Run the downloaded `TBH-Trainer-*.exe` *(run as Administrator if the game is running elevated)*. On first launch, complete **Access Verification**: copy your HWID, then enter your Access Key (or send an access request).
4. Confirm the header status turns green: `Attached TaskBarHero.exe (PID ...)`.
5. Toggle features as needed, use the top-right search box to filter, or click **`Restore All`** before closing to cleanly revert all memory hooks.

> [!WARNING]
> **Disclaimer:** This project is intended strictly for single-player / offline experimentation, quality-of-life testing, and educational reverse-engineering research. Features marked *Experimental* or *Offline Only* should not be used in online/ranked environments. Use at your own risk and back up your game saves before testing.
