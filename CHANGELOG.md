# Ore Chunk Reset 1.0.0

First public release — 2027-01-01.

## Core

- Seed-based ore vein regeneration using `AbstractOreFeature` placed features.
- Configurable ore list, carrier list, Y range and up to 64 nearby chunks.
- `reset`, `strip` / `clear`, `confirm`, `cancel` and `undo` commands.
- Replay follows the real generation-step order, including `UNDERGROUND_DECORATION` for Nether quartz and ancient debris.
- Undo snapshot for the most recent operation only; single use; server-memory lifetime only.
- Red warnings for large areas, destroyed structures, single-use undo and world backups.

## Graphical editor

- `/orechunkreset` without arguments opens the editor.
- Material-icon buttons for ores and carriers; click to add or remove the ID; selected entries are highlighted.
- Tooltips with localized block name and full ID; paged icon rows when needed.
- Auto-discovery of ores from the loaded registry and carriers from the current dimension's ore `RuleTest`s, including modded planet materials.
- Dimension-aware ore availability and carrier rules; unavailable ores show a red “不可用” badge and a dedicated message.
- Fixed the Undo tooltip into three stable lines.
- The unavailable-ore tooltip keeps only “当前维度不可用”.
- Fixed the carrier palette so Mercury carriers do not appear in the Overworld.

## Requirements

- Minecraft 26.3
- Fabric Loader >=0.15.3 (tested with 0.20.1)
- Fabric API >=0.166.2+26.3
- Java 25

## Verification

- GUI open, material icons, paging, unavailable-message click, reset → confirm → undo, and single-use undo rejection.
- Main-world diamond reset: 32 → 27 selected ores, 5 changed blocks, undo restored 5, second undo rejected.
- Nether quartz accepted in the Nether (test chunk 128 → 128 after reset) and rejected in the Overworld.
- Mars iron ore accepts Mars stone in Mars; Overworld aluminium ore rejects Mercury dark regolith.
- 64 chunks accepted; 65 rejected.
