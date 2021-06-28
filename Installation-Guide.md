## Pre-requisites

### Dependencies

The plugin requires **Vault** and one of its supporting economy plugins to be enabled.

### Soft-Dependencies

The plugin supports the following:
* **ItemsAdder** - download the [add-on](https://www.spigotmc.org/resources/customshop-itemsadder-add-on.93353/) to add compatibility.
* **ProtocolLib** - uses ProtocolLib as a soft-dependency for packet listeners to increase stability with the library and other plugins.
* **LocaleLib** - uses LocaleLib to translate items without display name to player's client language.
* **Towny** - supports Build & Destroy permissions, and configurable restriction to allow players to be able to create/remove shops only in shop plots. Players can still interact with shops regardless of area's ItemUse or Switch permissions.
* **WorldGuard** - supports effective Build permissions for both creating and destroying shops.
* **Lands** - supports BLOCK_BUILD and BLOCK_BREAK flags for creating and destroying shops respectively.

## Installation

1. Download the zip folder in the [spigot page](https://www.spigotmc.org/resources/customshop-1-14-x-1-17.92629/) containing the latest version of the plugin .jar file and a resource pack folder called "CustomShop".
2. Put the .jar file in your server's "plugins" folder.
3. Combine the resource pack needed to render the custom shop's textures with your server resource pack or put it in your personal resource pack folder. _(Ignore this step if you have ItemsAdder installed, refer to the [ItemsAdder's Add-On](https://www.spigotmc.org/resources/customshop-itemsadder-add-on.93353/) instead)_
4. Start/restart the server.

## Deconflict Table (Custom Model IDs)

The following IDs for both `Material.PAPER` and `Material.PLAYER_HEAD` are used for custom shops. If these model data conflicts with other plugins, change **BOTH** the conflicting IDs in paper's JSON and the respective IDs in `config.yml`. _(You can safely ignore this if you have ItemsAdder installed)_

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