```yaml
# Messages shown to players for various currency-related actions
messages:
  invalid_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Invalid currency name.'
  no_permission: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You do not have permission to do that!'
  not_enough_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You don''t have enough %currency%'
  your_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You have <yellow>%amount% <white>%currency%'
  other_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <yellow>%player%''s %currency%: %amount%'
  not_withdrawal_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <red>%currency% is not withdrawable!'
  withdraw_successful: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You have withdrawn <yellow>%amount% %currency%!'
  admin_set_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Successfuly set <yellow>%player%''s %currency% to <yellow>%amount%.'
  admin_give_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Successfuly given <yellow>%amount% %currency% to <yellow>%player%.'
  player_give_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You have received <yellow>%amount% %currency% <white>from <yellow>%sender%.'
  admin_remove_currency: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Successfuly removed <yellow>%amount% %currency% from <yellow>%player%.'
  currency_redeem: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <yellow>You redeemed <white>%amount% %currency%'
  currency_send: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <yellow>You have sent <white>%amount% %currency% <yellow>to <white>%player%'
  currency_cant_send_to_yourself: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You can''t send currency to yourself.'
  currency_received: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <yellow>You received <white>%amount% %currency% <yellow>from <white>%player%.'
  currency_received_console: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>You have received <white>%amount% %currency%.'
  not_a_number: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>%input% is not a number!'
  player_not_online: '<gradient:#FFFF00:#FFD700:#FFA500><bold>PRISON</bold></gradient> <dark_gray>»</dark_gray> <white>Player <yellow>%player% <white>is not online!'
  currency_message_disabled: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>%currency% Messages <yellow><bold>OFF'
  currency_message_enabled: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>%currency% Messages <yellow><bold>ON'
  bulk_confirm: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>This gives <yellow>%amount% %currency%</yellow> to <yellow>%targets%</yellow> and cannot be undone. Run <yellow>%command%</yellow> to confirm.'
  bulk_started: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Paying <yellow>%targets%</yellow>...'
  bulk_finished: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Gave <yellow>%amount% %currency%</yellow> to <yellow>%targets%</yellow> account(s).'
  bulk_no_targets: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <red>No players matched that target.'
  top_empty: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <white>Nobody has any %currency% yet.'
  top_failed: '<gradient:#FFFF00:#FFD700:#FFA500><bold>CURRENCIES</bold></gradient> <dark_gray>»</dark_gray> <red>Could not load the leaderboard. Check the console.'
# Richest-players leaderboard, shown by '/<currency> top [page]'.
# Works for every currency below, including any you add yourself.
leaderboard:
  # How many players one page shows.
  players-per-page: 10
  # How far players can page back. Higher values mean heavier database queries.
  max-pages: 10
  # Results are cached for this many seconds so a busy server can't hammer the database.
  cache-seconds: 60
  # Shown when a UUID on the leaderboard has never been seen on this server.
  unknown-player-name: 'Unknown Player'
  # Placeholders: %currency%, %currency_name%, %page%
  # On a {FOR_EACH_PLAYER} line you also get %position%, %player%, %amount%, %amount_raw%
  format:
    - ' '
    - '<gradient:#FFD700:#FFA500><bold>TOP %currency%</bold></gradient> <dark_gray>(page %page%)'
    - ' '
    - '{FOR_EACH_PLAYER} <yellow>%position%.</yellow> <white>%player% <dark_gray>-</dark_gray> <gold>%amount%'
    - ' '

# Configuration for each available currency
currencies:
  money:
    enabled: true # If false, players won't be able to use this currency
    starting-amount: 1000000  # Initial balance for new players
    max-amount: "1E48"  # Effectively unlimited (supports S-scale and beyond); set a plain number to impose a cap
    display-name: "Money"  # Shown in GUI or messages
    format: "#,##0.##"  # Number formatting
    short-format: true  # Enables short formatting like 1M, 1B
    trim-zeros: true  # Removes trailing zeros
    prefix: "$"  # Added before the amount
    suffix: ""  # Added after the amount
    physical-item:  # Configuration for redeemable item
      material: PAPER  # Item type
      custom_model_data: 0  # Custom model data for resource packs
      name: '<gradient:#FFFF00:#FFD700:#FFA500>%amount% <bold>Money</bold></gradient>' # Display name
      lore:
        - '<yellow>➥ <white>Right-Click to Redeem'  # Description/lore line
  tokens:
    enabled: true
    starting-amount: 1000000
    max-amount: "1E48"  # Effectively unlimited (supports S-scale and beyond); set a plain number to impose a cap
    display-name: "Tokens"
    format: "#.##"
    short-format: true
    trim-zeros: true
    prefix: "✪"
    suffix: ""
    physical-item:
      material: SUNFLOWER
      custom_model_data: 0
      name: '<gradient:#FFFF00:#FFD700:#FFA500>%amount% <bold>Tokens</bold></gradient>'
      lore:
        - '<yellow>➥ <white>Right-Click to Redeem'
  gems:
    enabled: true
    starting-amount: 1000000
    max-amount: "1E48"  # Effectively unlimited (supports S-scale and beyond); set a plain number to impose a cap
    display-name: "Gems"
    format: "#.##"
    short-format: true
    trim-zeros: true
    prefix: "✧"
    suffix: ""
    physical-item:
      custom_model_data: 0
      material: EMERALD
      name: '<gradient:#FFFF00:#FFD700:#FFA500>%amount% <bold>Gems</bold></gradient>'
      lore:
        - '<yellow>➥ <white>Right-Click to redeem'
# Help menu shown to players
currency-help-menu:
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow><bold>%currency% Help'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow>/%currency% balance [player]'
  - '<yellow>/%currency% pay [player] [amount]'
  - '<yellow>/%currency% withdraw [amount]'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'


# Help menu for admins
currency-admin-help-menu:
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow><bold>%currency% Admin Help'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
  - '<yellow>/%currency% set [player] [amount]'
  - '<yellow>/%currency% give [player] [amount]'
  - '<yellow>/%currency% remove [player] [amount]'
  - '<yellow><strikethrough>-------<white><strikethrough>-------<yellow><strikethrough>--------<white><strikethrough>--------<yellow><strikethrough>--------<white><strikethrough>-------<yellow><strikethrough>-------'
# How often player data is saved (in seconds)
player_data_save_interval: 60
```

## Handling very large amounts (OP servers)

Currency balances are stored and calculated with **arbitrary precision**, so OP-prison economies
stay exact at any scale — amounts in the sextillions/septillions (`S`) and beyond are counted to
the last unit, with no silent rounding on huge balances. This applies end to end: balances, the
`give`/`set`/`remove`/`pay` commands, rank/prestige/rebirth costs, and mining income are all exact.

- **`max-amount` / `starting-amount`** accept exact very large values written in full (e.g.
  `1000000000000000000000000`, 10²⁴) or scientific notation (e.g. `"1E48"`). The shipped default
  `max-amount` is now **effectively unlimited** (`1E48`), so players reach `S`-scale and beyond out
  of the box — set a plain number to impose a cap. *Servers that updated from an older version:*
  raise `max-amount` in your existing `currencies.yml` to lift the old 1-quadrillion cap.
- **`short-format: true`** renders large numbers compactly: `1.5k`, `3.2M`, `7.8B`, … up to `S`
  (10²⁴) and `D` (10³⁶), then switches to scientific notation (e.g. `1.23E45`) for anything larger —
  it never errors on extreme values. The abbreviated number obeys the same **`format:`** pattern as
  the full number, so the decimal places you configure are the decimal places you get: `#` renders
  5,503,000,000,000 as `6T`, `#.#` as `5.5T`, and `#,##0.###` as `5.503T`. If rounding pushes the
  number up to a full thousand it carries to the next tier (999,600 with `#` renders as `1M`, never
  `1000k`).
- **`trim-zeros: true`** drops trailing decimal zeros and keeps the tier letter — `5.00k` becomes
  `5k`, `5.50k` becomes `5.5k`. Set it to `false` to always show the decimals your `format:` asks
  for.
- **Admin `give` reports the amount actually credited**, so a `max-amount` cap can't be mistaken for
  a full give.
- Existing balances are **migrated automatically** on first start after updating. Works on
  MySQL/MariaDB, SQLite and H2.