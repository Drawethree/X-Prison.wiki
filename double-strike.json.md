```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.DoubleStrikeEnchant",
  "id": 32,
  "rawName": "doublestrike",
  "name": "<red>Double Strike</red>",
  "enabled": true,
  "chance": 0.0032,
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
    "guiSlot": 40,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Double Strike</red>",
    "material": "WIND_CHARGE",
    "customModelData": 0,
    "slot": 40,
    "page": 1,
    "description": [
      "<gray>Chance to proc <white>every enchant</white></gray>",
      "<gray>on your pickaxe a second time.</gray>",
      "<dark_gray>Area enchants included.</dark_gray>"
    ]
  }
}
```
