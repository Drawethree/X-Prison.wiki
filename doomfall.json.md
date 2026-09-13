```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.DoomfallEnchant",
  "id": 34,
  "rawName": "doomfall",
  "name": "<red>Doomfall</red>",
  "enabled": true,
  "chance": 0.00032,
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
    "guiSlot": 42,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Doomfall</red>",
    "material": "FIRE_CHARGE",
    "customModelData": 0,
    "slot": 42,
    "page": 1,
    "description": [
      "<gray>Summons the power of the prophet</gray>",
      "<gray>and rains <red>TNT</red> <gray>down onto your mine.</gray>",
      "<dark_gray>8 strikes, each blasting a sphere.</dark_gray>"
    ]
  }
}
```
