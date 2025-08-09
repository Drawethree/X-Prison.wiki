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
    CMD:
      - lp user %player% perm set essentials.warps.A
  '2':
    Prefix: <aqua><bold>B</bold></aqua>
    Cost: 500000
    CMD:
      - lp user %player% perm set essentials.warps.B
      - pmine forceupgrade %player%
  '3':
    Prefix: <red><bold>C</bold></red>
    Cost: 1000000
    CMD:
      - lp user %player% perm set essentials.warps.C
      - pmine forceupgrade %player%
  '4':
    Prefix: <light_purple><bold>D</bold></light_purple>
    Cost: 1500000
    CMD:
      - lp user %player% perm set essentials.warps.D
      - pmine forceupgrade %player%
  '5':
    Prefix: <yellow><bold>E</bold></yellow>
    Cost: 2000000
    CMD:
      - lp user %player% perm set essentials.warps.E
      - pmine forceupgrade %player%
  '6':
    Prefix: <white><bold>F</bold></white>
    Cost: 2500000
    CMD:
      - lp user %player% perm set essentials.warps.F
      - pmine forceupgrade %player%
  '7':
    Prefix: <dark_blue><bold>G</bold></dark_blue>
    Cost: 3000000
    CMD:
      - lp user %player% perm set essentials.warps.G
      - pmine forceupgrade %player%
  '8':
    Prefix: <dark_green><bold>H</bold></dark_green>
    Cost: 3500000
    CMD:
      - lp user %player% perm set essentials.warps.H
      - pmine forceupgrade %player%
  '9':
    Prefix: <dark_aqua><bold>I</bold></dark_aqua>
    Cost: 4000000
    CMD:
      - lp user %player% perm set essentials.warps.I
      - pmine forceupgrade %player%
  '10':
    Prefix: <dark_red><bold>J</bold></dark_red>
    Cost: 4500000
    CMD:
      - lp user %player% perm set essentials.warps.J
      - pmine forceupgrade %player%
  '11':
    Prefix: <dark_purple><bold>K</bold></dark_purple>
    Cost: 5000000
    CMD:
      - lp user %player% perm set essentials.warps.K
      - pmine forceupgrade %player%
  '12':
    Prefix: <gold><bold>L</bold></gold>
    Cost: 5500000
    CMD:
      - lp user %player% perm set essentials.warps.L
      - pmine forceupgrade %player%
  '13':
    Prefix: <gray><bold>M</bold></gray>
    Cost: 6000000
    CMD:
      - lp user %player% perm set essentials.warps.M
      - pmine forceupgrade %player%
  '14':
    Prefix: <dark_gray><bold>N</bold></dark_gray>
    Cost: 6500000
    CMD:
      - lp user %player% perm set essentials.warps.N
      - pmine forceupgrade %player%
  '15':
    Prefix: <blue><bold>O</bold></blue>
    Cost: 7000000
    CMD:
      - lp user %player% perm set essentials.warps.O
      - pmine forceupgrade %player%
  '16':
    Prefix: <green><bold>P</bold></green>
    Cost: 7500000
    CMD:
      - lp user %player% perm set essentials.warps.P
      - pmine forceupgrade %player%
  '17':
    Prefix: <aqua><bold>Q</bold></aqua>
    Cost: 8000000
    CMD:
      - lp user %player% perm set essentials.warps.Q
      - pmine forceupgrade %player%
  '18':
    Prefix: <red><bold>R</bold></red>
    Cost: 8500000
    CMD:
      - lp user %player% perm set essentials.warps.R
      - pmine forceupgrade %player%
  '19':
    Prefix: <light_purple><bold>S</bold></light_purple>
    Cost: 9000000
    CMD:
      - lp user %player% perm set essentials.warps.S
      - pmine forceupgrade %player%
  '20':
    Prefix: <yellow><bold>T</bold></yellow>
    Cost: 9500000
    CMD:
      - lp user %player% perm set essentials.warps.T
      - pmine forceupgrade %player%
  '21':
    Prefix: <white><bold>U</bold></white>
    Cost: 10000000
    CMD:
      - lp user %player% perm set essentials.warps.U
      - pmine forceupgrade %player%
  '22':
    Prefix: <dark_blue><bold>V</bold></dark_blue>
    Cost: 10500000
    CMD:
      - lp user %player% perm set essentials.warps.V
      - pmine forceupgrade %player%
  '23':
    Prefix: <dark_green><bold>W</bold></dark_green>
    Cost: 11000000
    CMD:
      - lp user %player% perm set essentials.warps.W
      - pmine forceupgrade %player%
  '24':
    Prefix: <dark_aqua><bold>X</bold></dark_aqua>
    Cost: 11500000
    CMD:
      - lp user %player% perm set essentials.warps.X
      - pmine forceupgrade %player%
  '25':
    Prefix: <dark_red><bold>Y</bold></dark_red>
    Cost: 12000000
    CMD:
      - lp user %player% perm set essentials.warps.Y
  '26':
    Prefix: <dark_purple><bold>Z</bold></dark_purple>
    Cost: 12500000
    CMD:
      - lp user %player% perm set essentials.warps.Z
      - pmine forceupgrade %player%
```