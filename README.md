<div align="center">

<!-- Add your banner/logo image here later, e.g.:
<img src="banner.png" alt="RecipePin Banner" width="520">
-->

# RecipePin

![Environment](https://img.shields.io/badge/Environment-Client-blue?style=flat-square)
![Minecraft](https://img.shields.io/badge/Minecraft-26.3-brightgreen?style=flat-square)
![Mod Loader](https://img.shields.io/badge/Loader-Fabric%200.20.1+-dbd0b4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
[![GitHub Release](https://img.shields.io/github/v/release/keefalegends/RecipePin-release?style=flat-square&label=Latest%20Release)](https://github.com/keefalegends/RecipePin-release/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/keefalegends/RecipePin-release/total?style=flat-square&label=Downloads&color=success)](https://github.com/keefalegends/RecipePin-release/releases)

**A lightweight, 100% client-side recipe pinning & ingredient progress HUD for Minecraft 26.3 (Fabric).**

*Pin crafting, smelting, smithing, and stonecutting recipes cleanly to the corner of your screen and watch your inventory counts update in real time while mining or exploring.*

**Make sure to report any bugs or suggestions [here](https://github.com/keefalegends/RecipePin-release/issues)!**

Check out the [**Changelog**](CHANGELOG.md) or grab the [**Latest Release**](https://github.com/keefalegends/RecipePin-release/releases/latest).

</div>

---

## Features

<p align="center">
  <img width="600" alt="RecipePin HUD Preview" src="https://github.com/user-attachments/assets/5702e6aa-2344-46e5-be4e-988474739116" />
</p>

- **Minimalist Pill HUD:** Clean, semi-transparent capsules with smooth slide-in animations that automatically mirror when placed on the left side of your screen.
- **Multi-Workstation Support:**
  - **Crafting Table / Inventory** — supports shaped/shapeless recipes and Recipe Book multi-variant popups.
  - **Furnace, Blast Furnace & Smoker** — tracks the main smelting ingredient (fuel omitted).
  - **Stonecutter** — hover directly over any option in the 4×3 recipe grid or result slot without clicking first.
  - **Smithing Table** — hover the result slot with Template + Base + Addition placed to pin directly.
- **Quantity Multiplier (`x1`–`x64`):** Hover over a pinned HUD capsule while in a container screen and scroll up/down to scale target quantities and required ingredients.
- **Toggle Hide/Show HUD (`H`):** Hide or show the HUD during exploration without losing your pins—while keeping pins visible whenever Inventory or container screens are open.

<p align="center">
  <img width="600" alt="RecipePin Settings Screen" src="https://github.com/user-attachments/assets/86a74938-d0ed-4286-9089-df652d0e6f6f" />
</p>

- **In-Game Config Screen (via ModMenu):**
  - Customize **HUD Position** (`Top Right`, `Top Left`, `Bottom Right`, `Bottom Left`)
  - Adjust **HUD Scale** (`0.75x`–`1.50x`) and **HUD Vertical Offset** (`4px`–`240px`)
  - Set **Max Pinned Recipes** (`1`–`8`)
  - Toggle **UI Sound Effects**, **Slide-In Animation**, and **Update Notifier**
  - Direct **Report Bug / Issues** button inside the settings screen (`config/recipepin_config.json`)
- **Real-Time Tag & Slot Tracking:** Automatically merges duplicate slots, aggregates item tags (e.g., `#minecraft:planks`) with cycling icons, and highlights progress in **red** (missing) or **green** (ready).
- **Per-World & Per-Server Persistence:** Saves pinned recipes and multipliers separately per singleplayer save folder and multiplayer server IP in `config/recipepin.json`.
- **In-Game Update Notifier:** Asynchronously checks GitHub Releases on startup and posts a clickable `[Download]` notice in chat when a new version is released.

---

## Controls

All keybinds can be customized in *Options → Controls → Key Binds → Inventory*:

| Action | Default Input | Where / How |
| :--- | :--- | :--- |
| **Pin / Unpin Recipe** | **`P`** | Hover a Recipe Book entry (or variant popup), Stonecutter 4×3 grid option, Smithing/Furnace result slot, Inventory slot, held item, or an active HUD capsule |
| **Adjust Quantity (`x1`–`x64`)** | **Mouse Scroll** | Hover a pinned HUD capsule while any container/inventory screen is open |
| **Toggle Pin HUD** | **`H`** | Press in-game to hide/show HUD during exploration (remains visible inside container screens) |

---

## Requirements & Installation

- **Minecraft:** `26.3`
- **Java:** `25` or newer
- **Fabric Loader:** `>= 0.20.1`
- **Fabric API:** `>= 0.165.2+26.3`
- *(Optional)* **ModMenu:** Recommended to open the in-game Config Screen (`Configure...`)

1. Download the latest `recipepin-<version>.jar` from [**Releases**](https://github.com/keefalegends/RecipePin-release/releases/latest).
2. Place the `.jar` file inside your `.minecraft/mods` folder alongside **Fabric API**.
3. Launch Minecraft with **Fabric 26.3** (client-side only—no server installation required).

---

## Modpacks & Credits

- Created by **keefalegends**.
- Feel free to include **RecipePin** in modpacks (giving credit / linking back to this repository is appreciated).

## License

Licensed under the [MIT License](LICENSE).
