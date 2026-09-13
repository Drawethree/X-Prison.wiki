```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.PrismBreakEnchant",
  "id": 35,
  "rawName": "prismbreak",
  "name": "<light_purple>Prism Break</light_purple>",
  "enabled": true,
  "chance": 0.00032,
  "radius": 3,
  "explosionType": "SPHERE",
  "sounds": true,
  "maxBlocks": 0,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 30000,
  "countBlocksBroken": false,
  "removeBlocks": true,
  "eventStrategy": "AGGREGATE",
  "currency": "GEMS",
  "currencyToGive": "money",
  "bonusRewards": {
    "TOKENS": "level * 400",
    "GEMS": "level * 4"
  },
  "message": "<gradient:#FF55FF:#AA00AA><bold>ENCHANT </bold></gradient><dark_gray>» </dark_gray><gray>Your <light_purple><bold>Prism Break </bold></light_purple><gray>shattered crystals for <green><bold>%amount% %currency%</bold></green><gray>.</gray>",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 41,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<light_purple>Prism Break</light_purple>",
    "material": "AMETHYST_CLUSTER",
    "customModelData": 0,
    "slot": 41,
    "page": 1,
    "description": [
      "<gray>Summons crystals that shatter</gray>",
      "<gray>explosively, granting bonus</gray>",
      "<yellow>Tokens</yellow> <gray>and</gray> <green>Gems</green><gray>.</gray>"
    ]
  }
}
```
