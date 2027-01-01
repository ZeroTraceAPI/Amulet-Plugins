# Multi Tools Features

Multi Tools extends Amulet Editor with tools for editing Minecraft worlds, inventories, players, entities, and other game data. This overview describes the maintained source. Available features may vary by Minecraft edition, world version, and plugin release.

> [!WARNING]
> Back up your worlds before making changes. Some tools modify world data directly and cannot be undone.

## Inventory and Player Editing

- **Inventory Editor (Bedrock Edition):** Edits player inventories, hotbars, armor, offhand items, and Ender Chests through a visual item catalog. Supports item selection, search, counts, detailed item tooltips, drag and drop, copying, pasting, deletion, and import / export of individual items and inventories. Empty equipment slots display identifying icons.
  - **Player inventory transfers:** Imports / exports all inventory contents, just the inventory and hotbar, or just the Ender Chest. Contents-only imports preserve other player data. A full player backup is also available. Export dialogs suggest editable filenames such as `Inventory and Hotbar.nbt`.
  - **Undo and Redo:** Press `Ctrl + Z` to undo an edit or `Ctrl + Y` to redo it. The editor remembers up to 20 edits and clears the history after a successful Save.
  - **Item editing:** Supports customizing enchantments, names and lore, armor trims, banner and shield patterns, fireworks, and item NBT. Supported equipment can have its durability adjusted or restored, be made unbreakable, or be changed to another material while retaining its other item data. Items can also be marked to remain after death.
  - **Container editing:** Opens supported containers stored within inventories, including nested containers and bundles. Previews selected chests (including double, trapped, and copper chests), barrels, shulker boxes, hoppers, dispensers, droppers, furnaces, brewing stands, and crafters. Direct editing is available for supported Overworld containers without loot tables; other readable containers may be preview-only.
  - **Add-on support:** Loads extracted Bedrock Edition add-on packs for supported custom items, textures, and display names.
- **NBT Editor For Players:** Edits player data. In Bedrock Edition, select **Root** to see the full record, including inventories, attributes, abilities and effects. In Java Edition, choose **Inventory** or **EnderItems** for the Ender Chest. Use **Save File** to export the displayed data or **Save Player** to write changes to the world. Choose the same category when loading a file. Removing a player cannot be undone. The Java Edition local player cannot be removed here.
- **Set Player Data:** Changes player position, rotation, dimension, and game mode. Includes Bedrock Edition achievement restoration and Hardcore toggling where supported, along with a Java Edition Hardcore recovery option.

## Entity and Village Management

- **NBT Editor For Entities:** Finds entities in selected chunks or throughout the current dimension. Supports inspecting and editing their NBT, moving, copying, deleting, importing, and exporting entities. Includes filtering and location navigation.
- **Remap Villager Workstations (Bedrock Edition):** Supports inspecting villages, locating their centers and boundaries, exporting / restoring village sync data, deleting village data, and customizing villager trades (prices, enchantments, and trade availability). Includes a read-only villager chunk-data check that reports missing actor references in the console. Rebuild Village Data is unavailable.
- **Hard Coded Spawn Tool (Bedrock Edition):** Supports viewing, creating, modifying, copying, and removing supported structure spawn areas. Spawning remains subject to Minecraft's dimension and spawning rules.
- **Reset Vaults:** Clears stored reward-player tracking in vaults in the current dimension so they can be reused.

## Building and Block Editing

- **Finder Replacer:** Searches for blocks by name and properties, filters and selects results, edits block data, and applies replacements. Includes a block-list helper and saving / loading search results.
- **Material Counter:** Counts blocks in your selection. Overlapping areas count only once. Sort by selection order, name or quantity, hide air, or show readable names. Groups of 64 show the total in equal groups plus a remainder, even for items that stack differently. Export the displayed results as `TXT` or `CSV` without counting again.
- **Shape Painter:** Paints circles, diamonds, squares, pyramids, domes, bowls and walls. Press P to pause or resume the pointer. The tunnel option does not create a selection.
- **Random Filler:** Fill cycles through the shuffled Replace list at random positions. With **Replace blocks** checked, each matching block type and set of properties gets the same result. Blocks on the Keep list stay in place.
- **Image Or Maps To Frames:** Imports images, creates map walls using regular or glow item frames, reuses existing maps, exports map images, and manages stored map data.

## Selection and Chunk Management

- **Selection Position Tool:** Moves, stretches, and arranges selection boxes in different directions and patterns.
- **Selection Organizer Tool:** Saves, loads, combines, and edits selection boxes. Includes tools for deleting chunks outside selected areas.
- **Chunk Tool:** Saves, loads, copies, and repositions chunks. Includes options for transferring block, entity, and biome data, and selecting or deleting surrounding chunks. Only load chunk files from trusted sources.
- **Buffer World Tool:** Builds a smaller working world and transfers chunks, entities, and player data between compatible source and buffer worlds. Changes can be transferred back to the source world.

## World Management

- **Force Blending Tool:** Changes the world seed and prepares existing terrain for blending with newly generated chunks. Includes heightmap recalculation for supported Overworld workflows. Results depend on the dimension and surrounding terrain.
- **Del Portals, Items Border Walls (Bedrock Edition):** Removes stored portal records, border walls, or items from containers throughout the world. These operations can affect more than the current selection.

## Compatibility

Feature availability varies by Minecraft edition and world version. Some tools also support Java Edition, but not every Bedrock Edition feature is available in Java Edition. Features marked unavailable are not supported.
