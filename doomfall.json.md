```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.DoomfallEnchant",
  "id": 34,
  "rawName": "doomfall",
  "name": "<red>Doomfall</red>",
  "enabled": true,
  "chance": 0.0000032,
  "strikes": 8,
  "radius": 4,
  "spread": 12,
  "fallHeight": 20,
  "fallTicks": 14,
  "explosionType": "SPHERE",
  "maxBlocks": 2000,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 40000,
  "countBlocksBroken": false,
  "removeBlocks": true,
  "eventStrategy": "AGGREGATE",
  "currency": "GEMS",
  "currencyToGive": "money",
  "message": "<gradient:#FF5555:#AA0000><bold>ENCHANT </bold></gradient><dark_gray>» </dark_gray><gray>Your <red><bold>Doomfall </bold></red><gray>rained TNT for <green><bold>%amount% %currency%</bold></green><gray>.</gray>",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 35,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Doomfall</red>",
    "material": "TNT",
    "customModelData": 0,
    "slot": 35,
    "page": 1,
    "description": [
      "<gray>Summon the power of the prophet</gray>",
      "<gray>and rain TNT down onto your mine.</gray>"
    ]
  }
}
```
