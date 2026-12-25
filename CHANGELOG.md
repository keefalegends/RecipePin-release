# Changelog

All notable changes to **RecipePin** will be documented in this file.

## [0.6.2] - 2026-12-25

### Changed
- Updated mod icon in ModMenu to the new 3×3 grid & pushpin logo (`256×256`).
- Updated ModMenu description in `fabric.mod.json` to clearly summarize crafting, smelting, smithing, and stonecutting tracking.

## [0.6.1] - 2026-12-24

### Added
- **HUD Vertical Offset** slider (`4px`–`240px`) in the Config Screen to adjust vertical height along any screen edge just like HUD Scale.
- ModMenu author credit (`keefalegends`) and `custom.modmenu` metadata (`update_checker` + GitHub Releases link).
- Upgraded public release `README.md` with badges, controls table, and bug report links.

## [0.6.0] - 2026-12-24

### Added
- **Toggle Pin HUD** keybind (default **`H`**, customizable in Controls) to hide/show the HUD during in-game exploration while keeping pinned recipes visible whenever Inventory or container screens are open.

## [0.5.0] - 2026-12-24

### Added
- Native configuration screen (`RecipePinConfigScreen`) with optional **ModMenu** integration and `config/recipepin_config.json` persistence.
- Configurable **HUD Position** (`Top Right`, `Top Left`, `Bottom Right`, `Bottom Left` with automatic left-side mirroring), **HUD Scale** (`0.75x`–`1.50x`), **Max Pinned Recipes** (`1`–`8`), **UI Sound Effects**, **Slide-In Animation**, and **Update Notifier** toggles.
- **Report Bug / Issues** button in the config screen and `issues` contact link in `fabric.mod.json` pointing to GitHub Issues.

## [0.4.1] - 2026-12-16

### Improved
- Direct hover pinning on **Stonecutter** 4×3 recipe grid options without needing to click into the result slot first, plus `RecipeAccess.stonecutterRecipes()` lookup & JSON restore support.
- Added support for **Recipe Book multi-variant overlay popups** (`OverlayRecipeComponent`).
- Prioritized `SMELTING` recipes when pinning inside **Furnace / Blast Furnace / Smoker** screens, with a direct `input -> result` slot fallback for unlocked-late recipes.
- Added direct **Smithing Table** result-slot pinning (reads Template + Base + Addition slots directly).

## [0.4.0] - 2026-12-16

### Added
- Asynchronous in-game GitHub Releases update notifier with clickable `[Download]` chat link.

## [0.3.0] - 2026-12-16

### Added
- Mouse-scroll quantity multiplier (`x1`–`x64`) when hovering pinned HUD capsules, complete with gold `xN` badge, subtle click sound, and per-world JSON persistence.

## [0.2.0] - 2026-12-16

### Added
- Support for **Furnace / Blast Furnace / Smoker** (main ingredient only, fuel omitted), **Smithing**, and **Stonecutter** recipe types, plus station labels in HUD tooltips.

## [0.1.0] - 2026-12-16

### Added
- Minimalist Subnautica-inspired HUD capsules in the top-right corner (up to 5 pinned recipes).
- Real-time inventory ingredient counting with red/green status text, slot aggregation, and cycling icons for item tags.
- `P` keybind toggle to pin/unpin from the Vanilla Recipe Book, container/inventory slots, held main-hand item, or directly by hovering a HUD capsule.
- Bright capsule rendering above darkened container screen backgrounds.
- Hover tooltips on HUD capsules and individual ingredients (`Press [P] to unpin`).
- Subtle UI click sound feedback on pin and unpin.
- Smooth cubic ease-out slide-in animation for newly pinned capsules.
- Per-world (singleplayer) and per-server (multiplayer) JSON persistence in `config/recipepin.json`.
