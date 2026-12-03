```yaml
# Boosters: personal, time-limited multipliers players redeem from an item - ideal for a webstore.
#
# - A booster boosts one currency's income (target: the currency name, e.g. tokens) or Battle
#   Pass XP (target: battlepass-xp).
# - Redeeming a second booster for the same target never replaces the first: it waits in a queue
#   and starts when the running one ends.
# - Boosters only count down while the player is online, and survive restarts.
# - A currency booster stacks with the player's personal multiplier; together they are capped by
#   'player-max' in multipliers.yml. Battle Pass XP boosters are capped by 'boosters.max-multiplier'
#   in battlepass.yml.
#
# Commands (permission xprison.boosters.admin):
#   /boosters give <player|@online> <booster> [amount]  - give booster items (webstore command)
#   /boosters activate <player> <booster>              - queue a booster directly, works offline
#   /boosters clear <player> [target]                  - remove a player's boosters
# Players open /boosters to see their running and queued boosters.
#
# Placeholders:
#   %xprison_booster_<target>_multiplier%  e.g. %xprison_booster_tokens_multiplier%
#   %xprison_booster_<target>_time_left%
#   %xprison_booster_<target>_queued%      boosters waiting after the running one

# How many boosters a player can hold per target, the running one included.
max-queued-per-target: 5

# Commands that open the boosters menu.
commands:
  - boosters
  - booster

messages:
  redeemed-queued: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <white>Your <aqua>%multiplier%x %target%</aqua> booster was queued at position <aqua>#%position%</aqua>. It starts when the one before it ends.'
  activated: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <white>Your <aqua>%multiplier%x %target%</aqua> booster is now active for <aqua>%duration%</aqua>!'
  expired: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <gray>Your <white>%multiplier%x %target%</white> booster has run out.'
  queue-full: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <red>You already have the maximum number of <white>%target%</white> boosters queued.'
  unknown-booster: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <red>This booster no longer exists on this server. Please contact staff.'
  # %booster% is the booster id, %booster_name% its item name.
  received: '<gradient:#00FF87:#60EFFF><bold>BOOSTERS</bold></gradient> <dark_gray>»</dark_gray> <white>You received <aqua>%amount%x %booster%</aqua>. Right-click it to activate!'

# Target names shown in messages and the menu. Targets not listed show as written.
target-names:
  money: 'Money'
  tokens: 'Tokens'
  gems: 'Gems'
  battlepass-xp: 'Battle Pass XP'

# Your boosters. Each key is the booster id used in commands. Remove the '#' to enable the examples
# below, or write your own. 'duration' accepts 30s, 15m, 2h, 1d or combinations like 1h30m.
boosters: {}
#  tokens_2x_1h:
#    target: tokens
#    multiplier: 2.0
#    duration: 1h
#    item:
#      material: MAGMA_CREAM
#      name: '<gradient:#00FF87:#60EFFF><bold>2x Tokens Booster</bold></gradient> <gray>(1 hour)'
#      lore:
#        - ''
#        - '<gray>Doubles every token you earn'
#        - '<gray>for <white>1 hour</white> of play time.'
#        - ''
#        - '<yellow>Right-click to activate!'
#      glow: true
#  money_2x_1h:
#    target: money
#    multiplier: 2.0
#    duration: 1h
#    item:
#      material: EMERALD
#      name: '<gradient:#00FF87:#60EFFF><bold>2x Money Booster</bold></gradient> <gray>(1 hour)'
#      lore:
#        - ''
#        - '<gray>Doubles every sale'
#        - '<gray>for <white>1 hour</white> of play time.'
#        - ''
#        - '<yellow>Right-click to activate!'
#      glow: true
#  battlepass_xp_2x_1h:
#    target: battlepass-xp
#    multiplier: 2.0
#    duration: 1h
#    item:
#      material: EXPERIENCE_BOTTLE
#      name: '<gradient:#00FF87:#60EFFF><bold>2x Battle Pass XP Booster</bold></gradient> <gray>(1 hour)'
#      lore:
#        - ''
#        - '<gray>Doubles your Battle Pass XP'
#        - '<gray>for <white>1 hour</white> of play time.'
#        - ''
#        - '<yellow>Right-click to activate!'
#      glow: true

gui:
  title: '<gradient:#00FF87:#60EFFF><bold>YOUR BOOSTERS</bold></gradient>'
  rows: 4
  filler: BLACK_STAINED_GLASS_PANE
  slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25]
  active-item:
    material: LIME_DYE
    name: '<green><bold>ACTIVE</bold></green> <white>%multiplier%x %target%'
    lore:
      - ''
      - '<gray>Time left: <white>%time_left%'
      - '<gray>Source: <white>%source%'
  queued-item:
    material: GRAY_DYE
    name: '<yellow>#%position% in queue</yellow> <white>%multiplier%x %target%'
    lore:
      - ''
      - '<gray>Duration: <white>%time_left%'
      - '<gray>Starts when the booster before it ends.'
  empty-item:
    slot: 13
    material: BARRIER
    name: '<gray>You have no boosters'
    lore:
      - ''
      - '<gray>Redeem a booster item to see it here.'
  previous-page:
    slot: 27
    material: ARROW
    name: '<yellow>Previous page'
    lore: []
  next-page:
    slot: 35
    material: ARROW
    name: '<yellow>Next page'
    lore: []
```
