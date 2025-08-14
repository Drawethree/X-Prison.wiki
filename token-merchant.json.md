```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.CurrencyMerchantEnchant",
  "id": 28,
  "rawName": "tokenmerchant",
  "name": "<gold>Token Merchant</gold>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 100,
  "chance": 1.0,
  "currency": "TOKENS",
  "multiplierExpression": "1 + (level * 0.05)",
  "targetCurrency": "TOKENS",
  "pickaxeLevelRequired": 1,
  "initialCost": 50,
  "refund": {
    "enabled": true,
    "guiSlot": 37,
    "percentage": 50.0
  },
  "gui": {
    "name": "<gold>Token Merchant</gold>",
    "material": "GOLD_INGOT",
    "slot": 37,
    "description": [
      "<gray>Multiplies the amount of tokens gained</gray>",
      "<gray>by <yellow>Token Finder</yellow> based on level.</gray>",
      "<gray>Higher levels increases the multiplier to</gray> <green>6x</green> <gray>at Level 100.</gray>"
    ]
  }
}

```