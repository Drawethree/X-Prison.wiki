```yaml
messages:
  no_permission: '<red><bold>(!) <white>You do not have a permission to do that!'
  rank_up: '<gradient:#FFD700:#FFEA00><bold>RANKUP</bold> <dark_gray>»</dark_gray></gradient> <white>Congratulations, you ranked up from <yellow>%Rank-1% <white>to <yellow>%Rank-2%<white>.'
  not_enough_currency: '<gradient:#FFD700:#FFEA00><bold>RANKUP</bold> <dark_gray>»</dark_gray></gradient> <white>You don''t have enough %currency% to rankup. You need <yellow>%cost% %currency%'
  prestige_needed: '<gradient:#FFD700:#FFEA00><bold>RANKUP</bold> <dark_gray>»</dark_gray></gradient> <white>Please use <yellow>/prestige'
  rank_set: '<gradient:#FFD700:#FFEA00><bold>RANKUP</bold> <dark_gray>»</dark_gray></gradient> <white>You have set %player%''s rank to %rank%'
# Delimiter on progress bar
progress-bar-delimiter: ":"
# Length of progress bar
progress-bar-length: 20
# Currency this module works with (eg. money, tokens, gems)
currency: "money"
#Should players auto rankup if they have enough currency to rank up ?
auto-rank-up: false
#Interval in seconds to check for possible auto rank up
auto-rank-up-interval: 2
# Ranks settings
Ranks:
  '1':
    Prefix: <green><bold>A</bold></green>
    Cost: 0
    CMD:
      - lp user %player% perm set essentials.warps.A
```