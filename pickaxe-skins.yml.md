> **💡 ItemsAdder items:** The menu `filler` and the `info-item` / `reset-skin-item` `material:` fields accept an ItemsAdder custom item by its `namespace:id` — e.g. `material: "mypack:ruby_gem"`. If ItemsAdder isn't installed or the id is unknown, the icon falls back to a plain item and logs a warning. Vanilla material names keep working unchanged. *(The skin applied to the pickaxe itself still uses the pickaxe's own material.)*

```yaml
# Aliases for the main command of the plugin.
# Players can use any of these to open the skins GUI or use other skin features.
main-command-aliases:
  - skins
  - pickskin
  - skin

# Messages displayed to players for various events or errors.
messages:
  no-permission: '<yellow><bold>SKINS <dark_gray>» <red>You don''t have permission to activate this skin!'
  no-pickaxe: '<yellow><bold>SKINS <dark_gray>» <red>You must be holding a pickaxe.'
  skin-activated: '<yellow><bold>SKINS <dark_gray>» <gray>You have activated skin <#ffdd00>%skin%!</#ffdd00>'
  skin-reset: '<yellow><bold>SKINS <dark_gray>» <gray>You have reset your skin!'

# Sound effects used by the plugin for user feedback.
# These sounds are triggered by specific actions or responses.
sounds:
  click: UI_BUTTON_CLICK              # Played when a player interacts with GUI items.
  success: ENTITY_PLAYER_LEVELUP     # Played on successful skin activation.
  info: BLOCK_NOTE_BLOCK_PLING       # Played when showing info or tips.
  error: BLOCK_NOTE_BLOCK_BASS       # Played when an error or invalid action occurs.

# List of all available skins.
# Each skin must have a unique key and contains:
# - name: Display name (supports color codes)
# - description: Lore shown in the GUI
# - custom-model-data: Required value to match resource pack
# - item-model: Optional item model key, e.g. 'nexo:plasma_pickaxe' (1.21.3+ servers)
# - tooltip-style: Optional tooltip style key, e.g. 'nexo:legendary' (1.21.3+ servers)
# - multipliers: Boosts to in-game currencies while mining (1.5 = +50%)
# - enchant-proc-multiplier: Boosts the proc chance of every chance-based enchant
#   on the pickaxe (1.1 = +10% proc chance, capped at 100%). Omit or 1.0 = no boost.
# - pickaxe-exp-multiplier: Boosts pickaxe experience earned from mining. Omit or 1.0 = no boost.
# - battlepass-xp-multiplier: Boosts Battle Pass XP earned from mining. Omit or 1.0 = no boost.
# All of these stack multiplicatively with Pickaxe Quality and the Multipliers module.
# - permission: Required permission to unlock the skin
skins:
  plasma:
    name: '<gradient:#00ffff:#008b8b><bold>Plasma Surge</bold></gradient>'
    description:
      - '<gray>This skin boosts your gain of'
      - '<aqua><bold>all major currencies <gray>while mining.'
      - ' '
      - '<gold>Money <white>1.8x'
      - '<gold>Tokens <white>2.2x'
      - '<gold>Gems <white>1.5x'
      - ' '
      - '<gold>Enchant Procs <white>1.1x'
      - '<gold>Pickaxe XP <white>1.25x'
      - '<gold>Battle Pass XP <white>1.1x'
    custom-model-data: 110
    multipliers:
      money: 1.8
      tokens: 2.2
      gems: 1.5
    enchant-proc-multiplier: 1.1
    pickaxe-exp-multiplier: 1.25
    battlepass-xp-multiplier: 1.1
    permission: pickaxeskins.skin.plasma
  #corrupted:
    #name: '<gradient:#555555:#222222><bold>Corrupted Soul</bold></gradient>'
    #description:
      #- '<gray>This skin boosts your gain of'
      #- '<aqua><bold>all major currencies <gray>while mining.'
      #- ' '
      #- '<gold>Money <white>2.1x'
      #- '<gold>Tokens <white>2.6x'
      #- '<gold>Gems <white>1.9x'
      #- ' '
      #- '<gold>Enchant Procs <white>1.15x'
      #- '<gold>Pickaxe XP <white>1.5x'
      #- '<gold>Battle Pass XP <white>1.15x'
    #custom-model-data: 111
    #multipliers:
      #money: 2.1
      #tokens: 2.6
      #gems: 1.9
    #enchant-proc-multiplier: 1.15
    #pickaxe-exp-multiplier: 1.5
    #battlepass-xp-multiplier: 1.15
    #permission: pickaxeskins.skin.corrupted
# GUI configuration for the pickaxe skins menu
skins-gui:
  rows: 4                                # Number of rows in the GUI (max 6). 4 rows = 36 slots
  title: '<gradient:#9b59b6:#8e44ad><bold>PICKAXE SKINS</bold></gradient> '             # Title of the GUI (supports color codes)
  filler: BLACK_STAINED_GLASS_PANE       # Material used for filler items in unused slots
  skins-slots: [12,13,14,21,22,23]       # Specific slot positions where skins are displayed (0-based index)
  items:
    info-item:
      slot: 4                            # Slot index for the info/help item
      name: '<light_purple><bold>Information'       # Name of the item in the GUI
      material: ENCHANTED_BOOK           # Item material used
      custom_model_data: 0               # Optional model data (0 = vanilla)
      lore:
        - ' '
        - '<gray>Pickaxe Skins grant you powerful perks'
        - '<gray>that last the entire season'
        - ' '
        - '<gray>Check them out <light_purple><bold>below'
    reset-skin-item:
      slot: 31
      name: '<red><bold>Reset Skin'
      material: BARRIER
      custom_model_data: 0
      lore:
        - ' '
        - '<gray>Remove your active pickaxe skin'
        - '<gray>and return to the plain pickaxe look.'
        - ' '
        - '<red>Click to reset'
    # Returns to the menu the skins GUI was opened from - the Pickaxe Menu.
    # Only drawn when the skins GUI was opened from another menu; opening it
    # straight from /skins leaves the slot empty.
    back-item:
      enabled: true
      slot: 27
      name: '<red><bold>Go Back'
      material: ARROW
      custom_model_data: 0
      lore:
        - ' '
        - '<gray>Return to the pickaxe menu.'
  # Template for every skin drawn in the menu. The item is always the player's pickaxe with the
  # skin's custom-model-data, so players see the skin they'd get.
  # Placeholders: %skin% (skin name), %skin_id%, %status% (a status line below),
  # %status_tag% (a short status tag below - meant for the name).
  # A lore line containing %description% is replaced by the skin's own description lines.
  skin-item:
    name: '%skin% %status_tag%'
    lore:
      - '%description%'
      - ' '
      - '%status%'
    # The viewing player's state, used by %status% and %status_tag%:
    # locked   - missing the skin's permission (clicking sends messages.no-permission)
    # unlocked - has the permission, skin not applied to the held pickaxe
    # equipped - currently applied to the held pickaxe
    status:
      locked: '<red><bold>LOCKED</bold> <gray>You have not unlocked this skin.'
      unlocked: '<green><bold>UNLOCKED</bold> <gray>Click to equip!'
      equipped: '<gold><bold>EQUIPPED</bold> <gray>This skin is active.'
    status-tag:
      locked: '<dark_gray>[<red>Locked<dark_gray>]'
      unlocked: '<dark_gray>[<green>Unlocked<dark_gray>]'
      equipped: '<dark_gray>[<gold>Equipped<dark_gray>]'
```
