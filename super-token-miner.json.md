```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.CurrencyMerchantEnchant",
  "id": 33,
  "rawName": "supertokenminer",
  "name": "<gold>Super Token Miner</gold>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 100,
  "chance": 1.0,
  "currency": "GEMS",
  "multiplierExpression": "1 + (level * 10)",
  "targetCurrency": "TOKENS",
  "sourceEnchant": "tokenfinder",
  "pickaxeLevelRequired": 1,
  "initialCost": 5000,
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 44,
    "guiPage": 1,
    "percentage": 50.0
  },
  "gui": {
    "name": "<gold>Super Token Miner</gold>",
    "material": "YELLOW_DYE",
    "customModelData": 0,
    "slot": 44,
    "page": 1,
    "description": [
      "<gray>Multiplies, by thousands, the tokens</gray>",
      "<gray>gained from <yellow>Token Finder</yellow><gray>.</gray>",
      "<gray>Reaches</gray> <green>1001x</green> <gray>at Level 100.</gray>"
    ]
  }
}
```
