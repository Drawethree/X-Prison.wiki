```yaml
# Messages shown to players for various currency-related actions
messages:
  invalid_currency: '&e&lCURRENCIES &8» &fInvalid currency name.'
  no_permission: '&e&lCURRENCIES &8» &fYou do not have permission to do that!'
  not_enough_currency: '&e&lCURRENCIES &8» &fYou don''t have enough %currency%'
  your_currency: '&e&lCURRENCIES &8» &fYou have &e%amount% &f%currency%'
  other_currency: '&e&lCURRENCIES &8» &e%player%''s %currency%: %amount%'
  withdraw_successful: '&e&lCURRENCIES &8» &fYou have withdrawn &e%amount% %currency%!'
  admin_set_currency: '&e&lCURRENCIES &8» &fSuccessfuly set &e%player%''s %currency% to &e%amount%.'
  admin_give_currency: '&e&lCURRENCIES  &8» &fSuccessfuly given &e%amount% %currency% to &e%player%.'
  admin_remove_currency: '&e&lCURRENCIES &8» &fSuccessfuly removed &e%amount% %currency% from &e%player%.'
  currency_redeem: '&e&lCURRENCIES &8» &eYou redeemed &f%amount% %currency%'
  currency_send: '&e&lCURRENCIES &8» &eYou have sent &f%amount% %currency% &eto &f%player%'
  currency_cant_send_to_yourself: '&e&lCURRENCIES &8» &fYou can''t send currency to yourself.'
  currency_received: '&e&lCURRENCIES &8» &eYou received &f%amount% %currency% &efrom &f%player%.'
  currency_received_console: '&e&lCURRENCIES &8» &fYou have received &f%amount% %currency%.'
  not_a_number: '&e&lCURRENCIES &8» &f%input% is not a number!'
  player_not_online: '&e&lPRISON &8» &fPlayer &e%player%  &fis not online!'
  currency_message_disabled: '&e&lCURRENCIES &8» &f%currency% Messages &e&lOFF'
  currency_message_enabled: '&e&lCURRENCIES &8» &f%currency% Messages &e&lON'
# Configuration for each available currency
currencies:
  money:
    starting-amount: 1000000  # Initial balance for new players
    max-amount: 1000000000000000  # Max allowed currency
    display-name: "Money"  # Shown in GUI or messages
    format: "#,##0.##"  # Number formatting
    short-format: true  # Enables short formatting like 1M, 1B
    trim-zeros: true  # Removes trailing zeros
    prefix: "$"  # Added before the amount
    suffix: ""  # Added after the amount
    physical-item:  # Configuration for redeemable item
      material: PAPER  # Item type
      custom_model_data: 0  # Custom model data for resource packs
      name: '&e%amount% &fMoney'  # Display name
      lore:
        - '&e➥ &fRight-Click to Redeem'  # Description/lore line
  tokens:
    starting-amount: 1000000
    max-amount: 1000000000000000
    display-name: "Tokens"
    format: "#.##"
    short-format: true
    trim-zeros: true
    prefix: "⛃"
    suffix: ""
    physical-item:
      material: SUNFLOWER
      custom_model_data: 0
      name: '&e%amount% &fTokens'
      lore:
        - '&e➥ &fRight-Click to Redeem'
  gems:
    starting-amount: 1000000
    max-amount: 1000000000000000
    display-name: "Gems"
    format: "#.##"
    short-format: true
    trim-zeros: true
    prefix: "💠"
    suffix: ""
    physical-item:
      custom_model_data: 0
      material: EMERALD
      name: '&e%amount% &fGems'
      lore:
        - '&8➥ &fRight-Click to redeem'

# Help menu shown to players
currency-help-menu:
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'
  - '&e&l%currency% Help'
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'
  - '&e/%currency% balance [player]'
  - '&e/%currency% pay [player] [amount]'
  - '&e/%currency% withdraw [amount]'
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'

# Help menu for admins
currency-admin-help-menu:
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'
  - '&e&l%currency% Admin Help'
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'
  - '&e/%currency% set [player] [amount]'
  - '&e/%currency% give [player] [amount]'
  - '&e/%currency% remove [player] [amount]'
  - '&e&m-------&f&m-------&e&m--------&f&m--------&e&m--------&f&m-------&e&m-------'

# How often player data is saved (in seconds)
player_data_save_interval: 60


```