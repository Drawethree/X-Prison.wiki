```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.VirtualHandEnchant",
  "id": 31,
  "rawName": "sixthhand",
  "name": "<dark_purple>Sixth Hand</dark_purple>",
  "enabled": true,
  "chance": 0.002,
  "blocks": 6,
  "maxBlocks": 0,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 12000,
  "countBlocksBroken": false,
  "removeBlocks": false,
  "eventStrategy": "NONE",
  "currency": "GEMS",
  "currencyToGive": "money",
  "message": "<gradient:#FF55FF:#AA00AA><bold>ENCHANT </bold></gradient><dark_gray>» </dark_gray><gray>Your <dark_purple><bold>Sixth Hand </bold></dark_purple><gray>mined 6 virtual blocks for <green><bold>%amount% %currency%</bold></green><gray>.</gray>",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 39,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<dark_purple>Sixth Hand</dark_purple>",
    "material": "CAULDRON",
    "customModelData": 0,
    "slot": 39,
    "page": 1,
    "description": [
      "<gray>Chance to virtually mine <white>6 blocks</white></gray>",
      "<gray>at once, then procs your enchants again.</gray>",
      "<dark_gray>The blocks are paid out but left standing.</dark_gray>"
    ]
  }
}
```
