```yaml
messages:
 multi_received: "<gradient:#FFD700:#FFAA00><bold>MULTIPLIER</bold> <dark_gray>»</dark_gray></gradient> <gray>You've <gradient:#FFD700:#FFAA00><bold>ENABLED</bold></gradient> <gray>%currency% Multiplier x%multiplier% for %time%."
 multi_reset: "<gradient:#FFD700:#FFAA00><bold>MULTIPLIER</bold> <dark_gray>»</dark_gray></gradient> <red>Your %currency% Multiplier was reset."
# Rank Multipliers settings
ranks:
  god:
    tokens: 0.8
    gems: 0.8
    money: 0.8
  demigod:
    tokens: 0.8
    gems: 0.8
    money: 0.8
  premium:
    tokens: 0.8
    gems: 0.8
    money: 0.8
# Should the plugins check for LuckPerms groups instead of Xprison permissions?
use-luckperms-groups: true
# Interval for refreshing online players rank mulipliers in minutes
rank-multiplier-update-time: 5
currency-multipliers:
  money:
    global-max: 10.0
    player-max: 10.0
  tokens:
    global-max: 5.0
    player-max: 7.5
  gems:
    global-max: 5.0
    player-max: 7.5
```