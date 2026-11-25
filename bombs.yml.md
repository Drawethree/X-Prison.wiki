```yaml
# Cooldown in seconds between throwing another bomb
bomb-throw-cooldown: 3
# How far (in blocks) a bomb flies when you right-click the air or drop it. Right-clicking a block lands it on that block.
throw-distance: 5
# Whether blocks destroyed by a bomb count towards the player's blocks broken.
# true = the blocks are added to the blocks-broken counter and fire XPrisonBlockBreakEvent (block rewards, quests, Momentum, ...).
# false = bombs still sell / collect the blocks, trigger lucky blocks and reset mines, but do not count as mined blocks.
count-blocks-broken: false
# Visuals of a thrown bomb
animation:
  # Fly the TNT from the player's hand to the impact point.
  # false = the TNT appears at the impact point and just blinks there until it explodes.
  flight: true
  # Server-wide cap on bombs flying at the same moment. Bombs thrown above the cap skip the flight and still explode normally.
  max-concurrent-flights: 30
# Events that will cause the bomb to explode
# PlayerInteractEvent -> Will cause the bomb to explode on right click air / block
# PlayerDropItemEvent -> Will cause the bomb to explode when it is dropped by player
bomb-trigger-events:
  - PlayerInteractEvent
# Command aliases for /bombs command
bombs-command-aliases:
  - bomb
  - bombs
# All bomb types
# explode_particle: particle shown when the bomb explodes (default EXPLOSION_EMITTER, NONE = no particle).
#   Any particle that needs no extra data works, e.g. FLAME, CLOUD, LAVA, FIREWORK, SOUL_FIRE_FLAME.
# explode_particle_count: how many to spawn; above 1 they are spread across the blast radius.
# Each bomb 'item' takes custom_model_data, plus optional item_model and tooltip_style
# (namespaced keys such as 'nexo:tnt' from ItemsAdder / Nexo / Oraxen, 1.21.3+ servers).
bombs:
  tiny:
    radius: 3
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: TNT
      name: "<gradient:#00ff00:#7fff00><bold>TINY </gradient><gradient:#ff0000:#800000>Bomb</gradient>"
      lore:
        - " "
        - "<gray><italic>Drop it and run away!</italic>"
        - " "
        - "<gray>Creates explosion in 3x3 radius."
        - " "
      custom_model_data: 0
  small:
    radius: 5
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: TNT
      name: "<gradient:#ffff00:#ffa500><bold>SMALL </gradient><gradient:#ff0000:#800000>Bomb</gradient>"
      lore:
        - " "
        - "<gray>A slightly stronger blast."
        - "<gray>Creates explosion in 5x5 radius."
        - " "
      custom_model_data: 0
  normal:
    radius: 7
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: TNT
      name: "<gradient:#ffff00:#ffd700><bold>NORMAL </gradient><gradient:#ff0000:#800000>Bomb</gradient>"
      lore:
        - " "
        - "<gray>Moderate explosive power."
        - "<gray>Creates explosion in 7x7 radius."
        - " "
      custom_model_data: 0
  large:
    radius: 10
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: TNT
      name: "<gradient:#ff0000:#8b0000><bold>LARGE </gradient><gradient:#ff0000:#8b0000>Bomb</gradient>"
      lore:
        - " "
        - "<gray>Big boom, big range."
        - "<gray>Creates explosion in 10x10 radius."
        - " "
      custom_model_data: 0
  mega:
    radius: 15
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: NETHER_STAR
      name: "<gradient:#8b0000:#ff0000><bold>MEGA </gradient><gradient:#ff0000:#8b0000>Bomb</gradient>"
      lore:
        - " "
        - "<red>Catastrophic power — run far!"
        - "<gray>Creates explosion in 15x15 radius."
        - " "
      custom_model_data: 0
# Messages
messages:
  player_offline: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <yellow>%player% <gray>is not online!"
  bomb_given: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <gray>You have given <yellow>x%amount% <reset> %item% <gray>to <yellow>%player%<gray>!"
  bomb_received: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <gray>You have received <yellow>x%amount% <reset>%item%<gray>!"
  bomb_invalid_type: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <red>%type% <gray>is not a valid bomb!"
  no-permission: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <red>Insufficient permissions!"
  items_sold: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <gray>Auto-sold %amount% items for <yellow>%price%<gray>."
  items_collected: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <gray>Collected <yellow>%amount%<gray> blocks into your inventory."
  cooldown: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <red>You can drop next bomb in %time% seconds."
  not_in_mine: "<gradient:#FF5555:#AA0000:#550000><bold>BOMBS</bold></gradient> <dark_gray>»</dark_gray> <red>You can only use bombs inside a mine."
```