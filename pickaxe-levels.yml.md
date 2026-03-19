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
```