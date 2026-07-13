```yaml
# Pickaxe Levels settings
levels:
  '1':
    # Pickaxe display name
    display_name: '<gray>Level I Pickaxe'
    # Number of blocks mined required to hit certain level
    blocks_required: 0
  '2':
    # Pickaxe display name
    display_name: '<green>Level II Pickaxe'
    # Number of blocks mined required to hit certain level
    blocks_required: 1000
    # Commands executed when reaching this level
    rewards:
      - tokens give %player% 10000000
# Progress bar delimiter
progress-bar-delimiter: ":"
# Length of progress bar
progress-bar-length: 20
# Display progress (level + exp) directly on player experience bar
show-pickaxe-level-progress-on-exp-bar: true
messages:
  pickaxe-level-up: '<yellow><bold>PICKAXE <dark_gray>» <white>Your pickaxe just leveled up to <yellow>Level %level%'
  pickaxe-progress: '<yellow><bold>PICKAXE <dark_gray>» <gray>Current progress: <yellow>%blocks%<gray>/<yellow>%blocks_required% Blocks'
  no-permission: '<yellow><bold>PICKAXE <dark_gray>» <red>You do not have permission to use this command.'
  admin-usage: '<yellow><bold>PICKAXE <dark_gray>» <gray>Usage: <yellow>/pickaxelevel set <player> <level>'
  admin-set: '<yellow><bold>PICKAXE <dark_gray>» <white>Set <yellow>%player%''s <white>pickaxe to <yellow>Level %level%<white>.'
  player-not-online: '<yellow><bold>PICKAXE <dark_gray>» <red>Player <yellow>%player% <red>is not online.'
  invalid-level: '<yellow><bold>PICKAXE <dark_gray>» <red>There is no pickaxe level <yellow>%level%<red>.'
  no-pickaxe-found: '<yellow><bold>PICKAXE <dark_gray>» <red>Player <yellow>%player% <red>has no pickaxe in their inventory.'
```