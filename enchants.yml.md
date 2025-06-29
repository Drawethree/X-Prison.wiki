```yaml
messages:
  no_pickaxe_found: "&cYou do not have any diamond pickaxe!"
  enchant_max_level: "&e&l(!) &eYou have already maxed out this enchantment"
  enchant_max_level_exceed: "&e&l(!) &eThis transaction would exceed the max level for this enchant."
  enchant_min_level_exceed: "&e&l(!) &eThis transaction would exceed the min level for this enchant."
  not_enough_tokens: "&cYou do not have enough tokens!"
  enchant_bought: "&e&lENCHANT &8» &c&l-%tokens% TOKENS"
  enchant_bought_multiple: "&e&lENCHANT &8» &7You have bought &f%amount% &7levels of %enchant%&r &7for &f%tokens% &7tokens."
  enchant_refunded: "&e&lREFUND &8» &7You have refunded &f%amount% &7levels of %enchant%"
  enchant_tokens_back: "&e&lREFUND &8» &7You have received &f%tokens% &7tokens back."
  enchant_cant_disenchant: "&c&l(!) &cThis enchant can't be disenchanted."
  enchant_no_level: "&e&l(!) &cYou do not have this enchant!"
  charity_other: "&a&l+ $%amount% &7(From %player%'s Charity)"
  charity_your: "&a&l+ $%amount% &7(From Your Charity)"
  blessing_other: "&6&l+ %amount% TOKENS &7(From %player%'s Blessing)"
  blessing_your: "&6&l+ %amount% TOKENS &7(From Your Blessing)"
  layer_disabled: "&e&l(!) &7You've &c&lDISABLED &7layer."
  layer_enabled: "&e&l(!) &7You've &a&lENABLED &7layer."
  block_booster_on: "&e&lENCHANT &8» &fBlock Booster &7has &Aactivated&7, &FX2 Blocks &7for &a&l5:00"
  block_booster_off: "&e&lENCHANT &8» &fBlock Booster &7has &cDeactivated&7."
  explosive_disabled: "&e&l(!) &7You've &c&lDISABLED &7explosive."
  explosive_enabled: "&e&l(!) &7You've &a&lENABLED &7explosive."
  value_no_permission: "&e&lVALUE &8» &7No Permission, Unlock at &fstore.ultraprison.net&7."
  value_no_pickaxe: "&e&lVALUE &8» &7You must hold an pickaxe in your hand."
  value_value: "&e&lVALUE &8» &f%player%'s &7Pickaxe Value: &f%tokens% Tokens&7."
  value_cooldown: "&e&lVALUE &8» &7Please wait &f%time% Seconds&7 before using this command again."
  pickaxe_given: "&e&lENCHANT &8» &fYou have given pickaxe to &e%player%"
  pickaxe_received: "&e&lENCHANT &8» &fYou have received pickaxe from &e%sender%"
  pickaxe_inventory_full: "&e&lENCHANT &8» &e%player% &chas full inventory!"
  prestige_finder: "&e&lPRESTIGE FINDER &8» &7You've just found a &fX%prestige% Prestige Level &7while mining."
  transaction_in_progress: "&e&lENCHANT &8» &cPlease wait for your other transaction to complete."
  pickaxe_level_required: "&e&lENCHANT &8» &cYou need to have at least &ePickaxe Level %pickaxe_level%&c in order to enchant this!"
# Should we keep UPC Enchanted pickaxes in players inventory when they die?
keep-pickaxes-on-death: true
# Action to open Enchanting menu while holding pickaxe. For multiple, separate them with ',' (LEFT_CLICK_BLOCK,RIGHT_CLICK_BLOCK,LEFT_CLICK_AIR,RIGHT_CLICK_AIR,PHYSICAL)
open-enchant-menu-action: "RIGHT_CLICK_AIR,RIGHT_CLICK_BLOCK"
# Enchant Menu Settings
enchant_menu:
  # GUI Name
  title: "&7Enchants Menu"
  # Filler items
  empty_slots: STAINED_GLASS_PANE:7
  # Number of GUI rows
  lines: 6
  # Slot where player's pickaxe should be displayed
  pickaxe_slot: 13
  # Should we show player's pickaxe in GUI ?
  pickaxe_enabled: true
  # Displaying Enchant Info
  item:
    lore:
      - "&7%description%"
      - " "
      - "&6&l* &ePrice: &f%cost%"
      - "&6&l* &eMax Level: &f%max_level%"
      - "&6&l* &eCurrent Level: &f%current_level%"
      - "&6&l* &eChance to trigger: &f%%chance%"
      - " "
      - "&7&o(( &f&oLeft-Click&7&o to add 1 level ))"
      - "&7&o(( &f&oRight-Click&7&o to add 10 levels ))"
      - "&7&o(( &f&oMiddle-Click&7&o to add 100 levels ))"
      - "&7&o(( &f&oPress 'Q'&7&o to buy as much as you can afford ))"
      - " "
      - "&c&lYou must have at least Level %pickaxe_level% on your pickaxe"
  # Help item settings
  help_item:
    enabled: true
    material: NAME_TAG
    #If you would like to use Base64 custom player skulls, just uncomment this line an change the Material above to PLAYER_HEAD
    #Base64: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvN2YzY2E0ZjdjOTJkZGUzYTc3ZWM1MTBhNzRiYThjMmU4ZDBlYzdiODBmMGUzNDhjYzZkZGRkNmI0NThiZCJ9fX0=
    slot: 15
    name: "&6&lHOW IT WORKS?"
    lore:
      - " "
      - "&6&l* &eLeft-Click &8» &7Buy 1 Level"
      - " "
      - "&6&l* &eRight-Click &8» &7Buy 10 Levels"
      - " "
      - "&6&l* &eMiddle-Click &8» &7Buy 100 Levels"
      - " "
      - "&6&l* &ePress Q &8» &7Buy MAX you can afford"
      - " "
      - "&7&o(( &f&oClick&7&o on the enchant to buy ))"
  # Disenchant item settings
  disenchant_item:
    enabled: true
    material: FLINT_AND_STEEL
    slot: 11
    name: "&c&lDISENCHANTING"
    lore:
      - " "
      - "&6&l* &eClick to open Disenchant GUI"
      - " "
# Disenchant menu settings
disenchant_menu:
  # GUI Name
  title: "&7Disenchant Menu"
  # Filler items
  empty_slots: STAINED_GLASS_PANE:7
  # Number of GUI rows
  lines: 6
  # Player's pickaxe GUI slot
  pickaxe_slot: 13
  # Should we show player's pickaxe in Disenchant GUI ?
  pickaxe_enabled: true
  # Displaying Enchant Info
  item:
    lore:
      - "&6&l* &eCurrent Level: &f%current_level%"
      - "&6&l* &eRefunded Price: &f%refund%"
      - " "
      - "&7&o(( &f&oLeft-Click&7&o to refund 1 level ))"
      - "&7&o(( &f&oRight-Click&7&o to refund 10 levels ))"
      - "&7&o(( &f&oMiddle-Click&7&o to refund 100 levels ))"
      - "&7&o(( &f&oPress 'Q'&7&o to refund ALL levels ))"
  # Help Item settings
  help_item:
    enabled: true
    material: NAME_TAG
    slot: 15
    name: "&6&lHOW IT WORKS?"
    lore:
      - " "
      - "&6&l* &eLeft-Click &8» &7-1 Levels"
      - " "
      - "&6&l* &eRight-Click &8» &7-10 Levels"
      - " "
      - "&6&l* &eMiddle-Click &8» &7-100 Levels"
      - " "
      - "&6&l* &e'Q' &8» &7-ALL Levels"
      - "&7&o(( &f&oClick&7&o on the enchant name to disenchant ))"
# Format of every pickaxe that has UPC Enchants on it
# %Enchant-X% represents the name + level of specific enchant (X = id)
Pickaxe:
  lore:
    - '&8&m------------------------'
    - '&E&lBLOCKS MINED: &f%Blocks%/%Blocks_Required%'
    - '&E&lPICKAXE LEVEL: &f%PickaxeLevel% &7[%PickaxeProgress%&7]'
    - '&8&m------------------------'
    - '%Enchant-1%'
    - '%Enchant-2%'
    - '%Enchant-3%'
    - '%Enchant-4%'
    - '%Enchant-5%'
    - '%Enchant-6%'
    - '%Enchant-7%'
    - '%Enchant-8%'
    - '%Enchant-9%'
    - '%Enchant-10%'
    - '%Enchant-11%'
    - '%Enchant-12%'
    - '%Enchant-13%'
    - '%Enchant-14%'
    - '%Enchant-15%'
    - '%Enchant-16%'
    - '%Enchant-17%'
    - '%Enchant-18%'
    - '%Enchant-19%'
    - '%Enchant-20%'
    - '%Enchant-21%'
    - '%Enchant-22%'
    - '%Enchant-23%'
# First Join Pickaxe Settings
first-join-pickaxe:
  # Should we give this pickaxe to players when they first join?
  enabled: true
  # Name of pickaxe
  name: "&e%player%'s Pickaxe"
  # Material of pickaxe
  material: DIAMOND_PICKAXE
  # Raw names + levels of specific enchants for first join pickaxe
  enchants:
    - efficiency 10
    - unbreaking 10
    - fortune 10
```