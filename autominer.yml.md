```yaml
# Settings for auto-miner regions
auto-miner-regions:
  # WorldGuard region name
  automine:
    # World where region is
    world: world
    # Rewards to give
    rewards:
      - 'money give %player% 1000'
      - 'tokens give %player% 10'
    # Interval of giving rewards (in seconds)
    reward-period: 5
    # Amount of blocks broken added to player every cycle
    blocks-broken: 5
messages:
  auto_miner_time_remove: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <gray>You have removed <white>%time% %timeunit% <gray>from <white>%player%<gray>.'
  not_enough_tokens: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <yellow>You do not have enough tokens! (Needed: %tokens%)'
  not_a_number: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <yellow>%input% is not a number!'
  player_not_online: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <white>Player <yellow>%player% <red>is not online!'
  autominer_disabled: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <white>You''ve <yellow><bold>DISABLED</bold> <white>AutoMiner.'
  autominer_enabled: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <white>You''ve <yellow><bold>ENABLED</bold> <white>AutoMiner.'
  auto_miner_enabled: ''
  auto_miner_disabled: ''
  auto_miner_no_pickaxe: ''
  auto_miner_time: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <white>You have <yellow>%time% <gray>of Auto-Miner time.'
  auto_miner_time_add: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <white>You added <yellow>%time% %timeunit% <white>to <yellow>%player%<gray>.'
  no_permission_autominer_info: '<gradient:#FFFF00:#FFD700:#FFA500><bold>AUTOMINER</bold></gradient> <dark_gray>»</dark_gray> <red>You do not have permission to use /autominer!'

```