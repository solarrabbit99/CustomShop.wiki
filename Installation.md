## Pre-requisites

### Dependencies

The plugin requires **ProtocolLib**, **Vault** and one of its supporting economy plugins to be enabled.

### Soft-Dependencies

The plugin supports Towny and WorldGuard permissions!
* Towny - supports Build & Destroy permissions, and configurable restriction to allow players to be able to create/remove shops only in shop plots. Players can still interact with shops regardless of area's ItemUse or Switch permissions.
* WorldGuard - supports effective Build permissions for both creating and destroying shops.

## Steps to Install

1. Download the zip folder in the link above containing the latest version of the plugin .jar file and a resource pack folder called "Custom Textures". (_For macOS users, both files should be in the visible when you open the folder; For windows users, both files fall under "CustomShop/CustomShop" directory. Ignore other files._)
2. Put the .jar file in your server's "plugins" folder.
3. Combine the resource pack needed to render the custom shop's textures with your server resource pack or put it in your personal resource pack folder.
4. Start/restart the server.

## Deconflicts

There are certain data that this plugin uses that may conflict with other
plugins or the serverpack.

### Custom Model IDs

The following IDs for both `Material.PAPER` and `Material.PLAYER_HEAD` are used for custom shops. Change **BOTH** the conflicting IDs in the items' JSON and the respective IDs in `config.yml`.

| **ID** | **Model**                  |
| ------ | -------------------------- |
| 100    | default_vending_machine    |
| 101    | wooden_vending_machine     |
| 102    | stone_vending_machine      |
| 103    | nether_vending_machine     |
| 104    | sand_vending_machine       |
| 105    | prismarine_vending_machine |
| 106    | ice_vending_machine        |
| 107    | blackstone_vending_machine |
| 108    | copper_vending_machine     |
| 109    | amethyst_vending_machine   |
| 200    | default_briefcase          |
| 201    | wooden_briefcase           |
| 202    | stone_briefcase            |
| 203    | nether_briefcase           |
| 204    | sand_briefcase             |
| 205    | prismarine_briefcase       |
| 206    | ice_briefcase              |
| 207    | blackstone_briefcase       |
| 208    | copper_briefcase           |
| 209    | amethyst_briefcase         |

### Inventory Title

The plugin uses two following inventory titles, and it is crucial for them to be unique to the plugin. Check if they conflict with other plugins. This is for `english` settings, check their names in the corresponding [language YAML files](https://github.com/zhenghanlee/CustomShop/tree/master/src/main/resources) if other languages are used.

1. `§e§lCustom Shops`
2. `§e§lAdmin Custom Shops`
3. `§5§lVending Machine`
4. `§5§lVending Machine Content`
5. `§5§lNewt's Briefcase`
6. `§5§lNewt's Briefcase Settings`