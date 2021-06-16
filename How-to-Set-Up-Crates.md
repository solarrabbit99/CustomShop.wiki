## Introduction

From Beta 2.4 onwards, CustomShop will no longer be handling key & crates. It has always been decided this way. Server owners should use proper crate plugins such as Crate Reloaded (Mystery Crate) or CratesPlus (examples given below). However, CustomShop will still be keeping track of players' shop designs unlock statuses. For unlock statuses to take effect, set `unlock-all` in _config.yml_ to **false**.

## Crate Rewards

### Conditions

CustomShop listens to block placement events for unlocking shop designs. The block must:

1. Be a player head of any design
2. Have a custom model data for a non-default model that is listed in CustomShop's `config.yml` (A default model is a model that is rendered to represent "locked" status of other shop designs)
3. Have a display name that is the same as the display name in `config.yml` that corresponds to the custom model data.

Set your rewards adhering to the above. Other than that, do whatever you want.

Upon placement of the player head, the player will be prompted to place the head again as a confirmation. If player has already the shop design unlocked, the player head will not be consumed.

### CustomShop Command

The plugin provides a way to give player rewards through a simpler console command, `/customshop givehead <player> <model_data> [url]`. **url** is an optional argument if you want another [custom player head design](https://minecraft-heads.com/custom-heads/). The url can be found at the bottom of any design's page (starting with `http://textures.minecraft.net/texture/...`).

## Crate Reloaded Example

![Crate Reloaded Example](https://i.imgur.com/x6mHfOi.png)

This is an example of a crate configuration that can be used in Crate Reloaded's `crate.yml`. As far as I know, only the premium version supports custom model data in terms of the items shown in the crate, which doesn't affect the rewards given if you use CustomShop's command. Refer below for free alternative, **CratesPlus**.

```
# -------------------------------------------------------------------------------------------------------------------
# An example of CustomShop Crate configuration
CustomShop:
  type: KEYCRATE # Set this crate to a block, and players may right click the block to use "keys"
  item: "TRIPWIRE_HOOK 1 name:&c[&6CustomShop_Key&c] lore:&8Right_click_on_crate_to_receive_a_shop! glow:true"
  animation: "ROULETTE"
  end-animation: "RANDOM"
  display-name: "&5&lCustomShop Crate"
  holographic:
    - "{crate-name}"
    - "{lore:1}"
  confirmation:
    enabled: false
    accept-button: "GREEN_STAINED_GLASS_PANE 1 name:&aYes lore:&fClick_here_to_open_{crate}!"
    decline-button: "RED_STAINED_GLASS_PANE 1 name:&4No"
  preview:
    enabled: true
    rows: 2
  buy:
    enabled: false
    cost: 0
  message:
    open: "{p}&eYou have opened the CustomShop Crate and obtained {item}&e!"
    broadcast: "{p}&e{player} opened the CustomShop Crate and obtained {item}&e!"
  effect:
    1:
      class: DiscoBall
      category: PERSISTENT
      relativeOffset: "0,2,0"
    2:
      class: Sound
      category: ANIMATION
      sound: BLOCK_LEVER_CLICK
    3:
      class: Sound
      sound: ENTITY_PLAYER_LEVELUP
      category: END
  reward:
    minimum-rewards: 1
    maximum-rewards: 1
    rewards:
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 101), display:(paper{CustomModelData:101} 1 name:&6Wooden_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 102), display:(paper{CustomModelData:102} 1 name:&6Stone_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 103), display:(paper{CustomModelData:103} 1 name:&6Nether_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 104), display:(paper{CustomModelData:104} 1 name:&6Sand_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 105), display:(paper{CustomModelData:105} 1 name:&6Prismarine_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 106), display:(paper{CustomModelData:106} 1 name:&6Ice_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 107), display:(paper{CustomModelData:107} 1 name:&6Blackstone_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 108), display:(paper{CustomModelData:108} 1 name:&6Copper_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 109), display:(paper{CustomModelData:109} 1 name:&6Amethyst_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 201), display:(paper{CustomModelData:201} 1 name:&6Wooden_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 202), display:(paper{CustomModelData:202} 1 name:&6Stone_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 203), display:(paper{CustomModelData:203} 1 name:&6Nether_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 204), display:(paper{CustomModelData:204} 1 name:&6Sand_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 205), display:(paper{CustomModelData:205} 1 name:&6Prismarine_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 206), display:(paper{CustomModelData:206} 1 name:&6Ice_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 207), display:(paper{CustomModelData:207} 1 name:&6Blackstone_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 208), display:(paper{CustomModelData:208} 1 name:&6Copper_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(customshop givehead {player} 209), display:(paper{CustomModelData:209} 1 name:&6Amethyst_Newt's_Briefcase)"

```

## CratesPlus example

![CratesPlus Example](https://i.imgur.com/SThE5zv.png)

This is an example of a crate configuration that can be used in CratesPlus's `config.yml`.

```
Crates:
  CustomShop:
    Type: KeyCrate
    Knockback: 0
    Broadcast: false
    Firework: true
    Color: DARK_GREEN
    Block: CHEST
    Preview: true
    Cooldown: 1
    Hide Percentages: true
    Permission: cratesplus.crate.cratename
    Hologram Text:
      - Hologram Line 1
      - Hologram Line 2
    Key:
      Item: TRIPWIRE_HOOK
      Name: "%type% Crate Key"
      Enchanted: true
    Winnings:
      "1":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 101
        Name: "&6Wooden Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 101
        Amount: 1
      "2":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 102
        Name: "&6Stone Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 102
        Amount: 1
      "3":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 103
        Name: "&6Nether Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 103
        Amount: 1
      "4":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 104
        Name: "&6Sand Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 104
        Amount: 1
      "5":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 105
        Name: "&6Prismarine Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 105
        Amount: 1
      "6":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 106
        Name: "&6Ice Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 106
        Amount: 1
      "7":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 107
        Name: "&6Blackstone Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 107
        Amount: 1
      "8":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 108
        Name: "&6Copper Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 108
        Amount: 1
      "9":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 109
        Name: "&6Amethyst Vending Machine"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 109
        Amount: 1
      "10":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 201
        Name: "&6Wooden Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 201
        Amount: 1
      "11":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 202
        Name: "&6Stone Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 202
        Amount: 1
      "12":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 203
        Name: "&6Nether Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 203
        Amount: 1
      "13":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 204
        Name: "&6Sand Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 204
        Amount: 1
      "14":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 205
        Name: "&6Prismarine Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 205
        Amount: 1
      "15":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 206
        Name: "&6Ice Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 206
        Amount: 1
      "16":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 207
        Name: "&6Blackstone Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 207
        Amount: 1
      "17":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 208
        Name: "&6Copper Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 208
        Amount: 1
      "18":
        Type: COMMAND
        Item Type: PAPER
        Percentage: 1
        Commands:
          - customshop givehead %name% 209
        Name: "&6Amethyst Newt's Briefcase"
        Metadata:
          ==: ItemMeta
          meta-type: UNSPECIFIC
          custom-model-data: 209
        Amount: 1
```

## Legacy Version

This is an example of a crate configuration that can be used in Premium Crate Reloaded's `crate.yml` for Beta 2.4.

```
# -------------------------------------------------------------------------------------------------------------------
# An example of CustomShop Crate configuration
CustomShop:
  type: KEYCRATE # Set this crate to a block, and players may right click the block to use "keys"
  item: "TRIPWIRE_HOOK 1 name:&c[&6CustomShop_Key&c] lore:&8Right_click_on_crate_to_receive_a_shop! glow:true"
  animation: "ROULETTE"
  end-animation: "RANDOM"
  display-name: "&5&lCustomShop Crate"
  holographic:
    - "{crate-name}"
    - "{lore:1}"
  confirmation:
    enabled: false
    accept-button: "GREEN_STAINED_GLASS_PANE 1 name:&aYes lore:&fClick_here_to_open_{crate}!"
    decline-button: "RED_STAINED_GLASS_PANE 1 name:&4No"
  preview:
    enabled: true
    rows: 2
  buy:
    enabled: false
    cost: 0
  message:
    open: "{p}&eYou have opened the CustomShop Crate and obtained {item}&e!"
    broadcast: "{p}&e{player} opened the CustomShop Crate and obtained {item}&e!"
  effect:
    1:
      class: DiscoBall
      category: PERSISTENT
      relativeOffset: "0,2,0"
    2:
      class: Sound
      category: ANIMATION
      sound: BLOCK_LEVER_CLICK
    3:
      class: Sound
      sound: ENTITY_PLAYER_LEVELUP
      category: END
  reward:
    minimum-rewards: 1
    maximum-rewards: 1
    rewards:
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:101,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Wooden Vending Machine\"}'}} 1), display:(paper{CustomModelData:101} 1 name:&r&6Wooden_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:102,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Stone Vending Machine\"}'}} 1), display:(paper{CustomModelData:102} 1 name:&r&6Stone_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:103,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Nether Vending Machine\"}'}} 1), display:(paper{CustomModelData:103} 1 name:&r&6Nether_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:104,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Sand Vending Machine\"}'}} 1), display:(paper{CustomModelData:104} 1 name:&r&6Sand_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:105,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Prismarine Vending Machine\"}'}} 1), display:(paper{CustomModelData:105} 1 name:&r&6Prismarine_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:106,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Ice Vending Machine\"}'}} 1), display:(paper{CustomModelData:106} 1 name:&r&6Ice_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:107,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Blackstone Vending Machine\"}'}} 1), display:(paper{CustomModelData:107} 1 name:&r&6Blackstone_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:108,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Copper Vending Machine\"}'}} 1), display:(paper{CustomModelData:108} 1 name:&r&6Copper_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:109,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Amethyst Vending Machine\"}'}} 1), display:(paper{CustomModelData:109} 1 name:&r&6Amethyst_Vending_Machine)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:201,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Wooden Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:201} 1 name:&r&6Wooden_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:202,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Stone Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:202} 1 name:&r&6Stone_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:203,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Nether Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:203} 1 name:&r&6Nether_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:204,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Sand Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:204} 1 name:&r&6Sand_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:205,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Prismarine Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:205} 1 name:&r&6Prismarine_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:206,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Ice Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:206} 1 name:&r&6Ice_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:207,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Blackstone Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:207} 1 name:&r&6Blackstone_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:208,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Copper Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:208} 1 name:&r&6Copper_Newt's_Briefcase)"
      - "unique:(), chance:(1), cmd:(give {player} minecraft:player_head{CustomModelData:209,SkullOwner:{Id:[I;-893508737,-1552592942,-1773711900,-1627534655],Properties:{textures:[{Value:'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzZlNjliMWM3ZTY5YmNkNDllZDk3NGY1YWMzNmVhMjc1ZWZhYmI4YzY0OWNiMmIxZmU5ZDZlYTYxNjZlYzMifX19'}]}},display:{Name:'{\"text\":\"&r&6Amethyst Newt\\'s Briefcase\"}'}} 1), display:(paper{CustomModelData:209} 1 name:&r&6Amethyst_Newt's_Briefcase)"

```