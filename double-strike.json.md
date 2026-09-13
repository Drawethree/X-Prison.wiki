```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.DoubleStrikeEnchant",
  "id": 32,
  "rawName": "doublestrike",
  "name": "<red>Double Strike</red>",
  "enabled": true,
  "chance": 0.000032,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 20000,
  "currency": "GEMS",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 32,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Double Strike</red>",
    "material": "WIND_CHARGE",
    "customModelData": 0,
    "slot": 32,
    "page": 1,
    "description": [
      "<gray>Has a chance to proc your</gray>",
      "<gray>enchants a second time.</gray>"
    ]
  }
}
```
