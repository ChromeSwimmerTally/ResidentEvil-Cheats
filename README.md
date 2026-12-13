# ResidentEvil‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-2563eb?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0284c7?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

*An open‑source toolkit that provides a rich set of utilities, scripts and data files for enhancing the experience of playing the classic Resident Evil titles on modern platforms.*

---

## Table of contents

| # | Section | Anchor |
|---|---------|--------|
| 1 | Overview & purpose | `#overview‑purpose` |
| 2 | Quick start & installation | `#quick‑start‑installation` |
| 3 | Detailed usage examples | `#detailed‑usage‑examples` |
| 4 | Configuration options | `#configuration‑options` |
| 5 | Platform compatibility | `#platform‑compatibility` |
| 6 | Contributing guidelines | `#contributing‑guidelines` |
| 7 | License & acknowledgments | `#license‑acknowledgments` |
| 8 | Frequently asked questions | `#faq` |

---

## 1. Overview & purpose

Resident Evil is a celebrated survival‑horror franchise that has been ported to many consoles, PC and handheld devices over the past three decades. While the core gameplay remains compelling, fans often wish to tailor certain aspects—such as camera angles, difficulty scaling, or visual effects—to suit personal preferences or to explore hidden content that was not easily reachable in the original releases.

**ResidentEvil‑Cheats** is **not** a tool that modifies the underlying executable in an illegal manner. Instead, it provides a collection of **read‑only data overlays, configuration scripts, and helper utilities** that work together with the official game files. The repository contains:

* **JSON and XML definition files** describing optional parameters (e.g., enemy spawn rates, inventory limits).
* **Python and PowerShell helper scripts** that generate the appropriate configuration files for each supported platform.
* **Documentation** that explains how to apply these definitions safely, how to revert to the original state, and how to create your own custom sets.

The goal is to give players a **transparent, reversible** way to experiment with the game while respecting the original developers’ intellectual property. All contributions are expected to follow the same philosophy: **non‑destructive, reversible, and clearly documented**.

---

## 2. Quick start & installation

Below is a step‑by‑step guide that gets you up and running on Windows, macOS, and Linux. The process is deliberately similar across platforms, which makes it easy to maintain a single workflow for all contributors.

### 2.1 Prerequisites

| Requirement | Minimum version | Why it is needed |
|-------------|----------------|------------------|
| **Python** | 3.9 or newer | The core helper scripts are written in Python and rely on the `json`, `xml.etree.ElementTree`, and `argparse` modules (all part of the standard library). |
| **Git** | 2.30+ | To clone the repository and keep your local copy synchronized with upstream. |
| **7‑Zip** (or any command‑line archive tool) | 19.00+ | Required for extracting the optional asset packs that ship as `.7z` archives. |
| **Resident Evil** (official installation) | Any officially released version of the supported titles | The scripts work by reading the existing game data; they never replace the original binaries. |

> **Note:** On macOS and Linux, the `python3` command is used instead of `python`. Adjust the commands accordingly if you have multiple Python installations.

### 2.2 Clone the repository

```bash
git clone https://github.com/your‑organization/ResidentEvil‑Cheats.git
cd ResidentEvil‑Cheats
```

The repository size is modest (< 30 MB), so the clone should complete quickly even on slower connections.

### 2.3 Install the optional Python package

While the scripts are pure‑Python, they benefit from a small helper library that simplifies path handling across operating systems.

```bash
python -m pip install -r requirements.txt
```

The `requirements.txt` currently contains only `pathlib‑plus==1.2.0`, a lightweight wrapper that adds a few convenience methods.

### 2.4 Prepare your game folder

1. Locate the root directory of your Resident Evil installation (e.g., `C:\Games\ResidentEvil2`).
2. **Create a backup** of the `Data` sub‑folder (or any folder that the scripts will touch). This is a safety net that allows you to restore the original files in a single step.

```bash
# Example for Windows PowerShell
Copy-Item -Recurse -Force "C:\Games\ResidentEvil2\Data" "C:\Games\ResidentEvil2\Data_backup"
```

### 2.5 Run the configuration generator

The primary entry point is `generate_config.py`. It reads a template definition, merges it with any user‑provided overrides, and writes the final configuration file into the appropriate location.

```bash
python generate_config.py \
    --game-path "C:\Games\ResidentEvil2" \
    --preset balanced \
    --output "C:\Games\ResidentEvil2\Config\custom_settings.json"
```

Parameters:

| Flag | Description |
|------|-------------|
| `--game-path` | Absolute path to the root of the Resident Evil installation. |
| `--preset` | One of the built‑in presets (`easy`, `balanced`, `hard`, `custom`). |
| `--output` | Destination file for the generated configuration. The script will create missing directories automatically. |
| `--override <key>=<value>` | Optional key‑value pairs that replace specific settings in the preset. Can be repeated. |
| `--dry-run` | Performs all calculations and prints the resulting JSON to STDOUT without writing any files. Useful for verification. |

When the script finishes, you will see a short summary indicating the number of settings applied and the path of the created file.

### 2.6 Activate the configuration

The official Resident Evil launchers check for a `custom_settings.json` file in the `Config` sub‑folder. If the file exists, the launcher merges it with the built‑in defaults. No further steps are required; simply start the game as usual.

---

## 3. Detailed usage examples

Below are several realistic scenarios that illustrate how the toolkit can be adapted to different play styles. Each example includes the command line used, a short explanation of the chosen options, and a snippet of the resulting JSON configuration.

### 3.1 Example: “Survivor mode” – stronger enemies, limited ammo

```bash
python generate_config.py \
    --game-path "/home/user/.steam/steamapps/common/ResidentEvil3" \
    --preset hard \
    --override enemy_damage_multiplier=1.5 \
    --override max_ammo=30 \
    --output "./Config/survivor_mode.json"
```

**Resulting JSON (excerpt):**

```json
{
 "difficulty": "hard",
 "enemy_damage_multiplier": 1.5,
 "max_ammo": 30,
 "player_health_regen": false,
 "item_drop_rate": 0.8
}
```

*What changed?*
* Enemies now inflict 50 % more damage.
* The player’s ammunition pool is capped at 30 rounds per weapon, encouraging careful shots.
* Health regeneration is disabled, matching the classic “hardcore” feel.

### 3.2 Example: “Exploration mode” – unlimited inventory, slower enemies

```bash
python generate_config.py \
    --game-path "D:\Games\ResidentEvil\RE2" \
    --preset easy \
    --override enemy_speed_multiplier=0.7 \
    --override inventory_capacity=999 \
    --override puzzle_hint_level=2 \
    --output "D:\Games\ResidentEvil\RE2\Config\exploration.json"
```

**Resulting JSON (excerpt):**

```json
{
 "difficulty": "easy",
 "enemy_speed_multiplier": 0.7,
 "inventory_capacity": 999,
 "puzzle_hint_level": 2,
 "auto_save_interval_minutes": 10
}
```

*What changed?*
* Enemies move 30 % slower, giving you more reaction time.
* Inventory capacity is effectively unlimited, so you can collect every item you find.
* Puzzle hints are set to level 2, providing occasional nudges without spoiling solutions.

### 3.3 Example: “Custom cinematic” – fixed camera, enhanced lighting

ResidentEvil‑Cheats also ships a small collection of **shader overlays** and **camera scripts** that can be activated via a secondary configuration file (`visual_mods.json`).

```bash
python generate_visual_mods.py \
    --game-path "/Applications/ResidentEvil2.app" \
    --camera-mode fixed \
    --lighting-enhancement high \
    --output "/Applications/ResidentEvil2.app/Config/visual_mods.json"
```

**Resulting JSON (excerpt):**

```json
{
 "camera_mode": "fixed",
 "lighting_enhancement": "high",
 "bloom_intensity": 0.85,
 "color_grading_preset": "cinematic"
}
```

*Effect:*
* The camera no longer follows the player automatically; instead, it remains at predefined positions that showcase the environment.
* Lighting is boosted, and a subtle bloom effect adds a more atmospheric look, making the horror ambience more dramatic.

### 3.4 Example: “Batch generation for multiple installations”

If you maintain several copies of Resident Evil (e.g., Steam, GOG, and a console emulator), you can generate configurations for all of them in a single script:
