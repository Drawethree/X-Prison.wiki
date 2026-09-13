```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.ProdigyEnchant",
  "id": 36,
  "rawName": "prodigy",
  "name": "<gold>Prodigy</gold>",
  "enabled": true,
  "chance": 0.00011,
  "amountToGive": "level * 50 * pickaxeLevel",
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 25000,
  "currency": "GEMS",
  "currencyToGive": "money",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 43,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<gold>Prodigy</gold>",
    "material": "DIAMOND",
    "customModelData": 0,
    "slot": 43,
    "page": 1,
    "description": [
      "<gray>A money payout that scales with</gray>",
      "<gray>your <aqua>pickaxe level</aqua><gray>, growing all</gray>",
      "<gray>the way to your server's maximum.</gray>"
    ]
  }
}
```
