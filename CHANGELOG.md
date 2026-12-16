# Changelog

All notable changes to **RecipePin** will be documented in this file.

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
