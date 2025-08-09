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
  '3':
    display_name: '<green>Level III Pickaxe'
    blocks_required: 5000
    rewards:
      - tokens give %player% 30000000
  '4':
    display_name: '<green>Level IV Pickaxe'
    blocks_required: 10000
    rewards:
      - tokens give %player% 40000000
  '5':
    display_name: '<green>Level V Pickaxe'
    blocks_required: 25000
    rewards:
      - tokens give %player% 50000000
  '6':
    display_name: '<green>Level VI Pickaxe'
    blocks_required: 50000
    rewards:
      - tokens give %player% 60000000
  '7':
    display_name: '<green>Level VII Pickaxe'
    blocks_required: 100000
    rewards:
      - tokens give %player% 70000000
  '8':
    display_name: '<green>Level VIII Pickaxe'
    blocks_required: 250000
    rewards:
      - tokens give %player% 80000000
  '9':
    display_name: '<green>Level IX Pickaxe'
    blocks_required: 500000
    rewards:
      - tokens give %player% 90000000
  '10':
    display_name: '<green>Level X Pickaxe'
    blocks_required: 1000000
    rewards:
      - tokens give %player% 100000000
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