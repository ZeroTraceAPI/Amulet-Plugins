# Multi Tools Features

Multi Tools extends Amulet Editor with tools for editing Minecraft worlds, inventories, players, entities, and other game data. This overview describes the maintained source. Available features may vary by Minecraft edition, world version, and plugin release.

> [!WARNING]
> Back up your worlds before making changes. Some tools modify world data directly and cannot be undone.

## Inventory and Player Editing

- **Inventory Editor (Bedrock Edition):** Edit player inventories, hotbars, armor, offhand items, and Ender Chests through a visual item catalog. Supports item selection, search, counts, detailed item tooltips, drag and drop, copying, pasting, deletion, and import / export of individual items and inventories. Empty equipment slots display identifying icons.
  - **Player inventory transfers:** Import / export all inventory contents, just the inventory and hotbar, or just the Ender Chest. Contents-only imports preserve other player data. A full player backup is also available. Export dialogs suggest editable filenames such as `Inventory and Hotbar.nbt`.
  - **Undo and Redo:** Press `Ctrl + Z` to undo an edit or `Ctrl + Y` to redo it. The editor remembers up to 20 edits and clears the history after a successful Save.
  - **Item editing:** Customize enchantments, names and lore, armor trims, banner and shield patterns, fireworks, and item NBT. Supported equipment can have its durability adjusted or restored, be made unbreakable, or be changed to another material while retaining its other item data. Items can also be marked to remain after death.
  - **Container editing:** Open supported containers stored within inventories, including nested containers and bundles. Preview selected chests (including double, trapped, and copper chests), barrels, shulker boxes, hoppers, dispensers, droppers, furnaces, brewing stands, and crafters. Direct editing is available for supported Overworld containers without loot tables; other readable containers may be preview-only.
  - **Add-on support:** Load extracted Bedrock add-on packs for supported custom items, textures, and display names.
- **NBT Editor For Players:** View and edit Bedrock player NBT, including inventories, attributes, abilities, effects, and other stored properties. The Root option in the Data dropdown exposes the complete player record. Includes NBT file import / export and player removal.
- **Set Player Data:** Change player position, rotation, dimension, and game mode. Includes Bedrock achievement restoration and Hardcore toggling where supported, along with an existing Java Hardcore recovery option.

## Entity and Village Management

- **NBT Editor For Entities:** Find entities in selected chunks or throughout the current dimension. Inspect and edit their NBT, move, copy, delete, import, and export entities. Includes filtering and location navigation.
- **Remap Villager Workstations (Bedrock Edition):** Inspect villages, locate their centers and boundaries, export / restore village sync data, delete village data, and customize villager trades (prices, enchantments, and trade availability). Includes an experimental villager chunk-data diagnostic. Rebuild Village Data is currently unavailable.
- **Hard Coded Spawn Tool (Bedrock Edition):** View, create, modify, copy, and remove supported structure spawn areas. Spawning remains subject to Minecraft's dimension and spawning rules.
- **Reset Vaults:** Clears stored reward-player tracking in vaults in the current dimension so they can be reused.

## Building and Block Editing

- **Finder Replacer:** Search for blocks by name and properties, filter and select results, edit block data, and apply replacements. Includes a block-list helper and saving / loading search results.
- **Material Counter:** Count blocks within a selection to estimate the materials used in a build. Sort results by selection order, name, or quantity, optionally exclude air, display readable names or groups of 64 blocks and the remainder, and export results as `TXT` or `CSV` without recounting.
- **Shape Painter:** Paint blocks using configurable shapes, including circles, squares, domes, pyramids, walls, and tunnels. Some brush functions may be incomplete.
- **Random Filler:** Fill selected areas with a mixture of blocks or replace specific blocks with randomized alternatives.
- **Image Or Maps To Frames:** Import images, create map walls using regular or glow item frames, reuse existing maps, export map images, and manage stored map data.

## Selection and Chunk Management

- **Selection Position Tool:** Move, stretch, and arrange selection boxes in different directions and patterns.
- **Selection Organizer Tool:** Save, load, combine, and edit selection boxes. Includes tools for deleting chunks outside selected areas.
- **Chunk Tool:** Save, load, copy, and reposition chunks. Includes options for transferring block, entity, and biome data, and selecting or deleting surrounding chunks. Only load chunk files from trusted sources.
- **Buffer World Tool:** Build a smaller working world and transfer chunks, entities, and player data between compatible source and buffer worlds. Changes can be transferred back to the source world.

## World Management

- **Force Blending Tool:** Change the world seed and prepare existing terrain for blending with newly generated chunks. Includes heightmap recalculation for supported Overworld workflows. Results depend on the dimension and surrounding terrain.
- **Del Portals, Items Border Walls (Bedrock Edition):** Remove stored portal records, border walls, or items from containers throughout the world. These operations can affect more than the current selection.

## Compatibility

Bedrock Edition is the primary maintenance and testing focus. Some tools also have Java Edition implementations, but full feature parity and compatibility across versions are not guaranteed. Experimental and unavailable functions are not recommended for ordinary world editing.
