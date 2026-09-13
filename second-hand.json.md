```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.VirtualHandEnchant",
  "id": 30,
  "rawName": "secondhand",
  "name": "<light_purple>Second Hand</light_purple>",
  "enabled": true,
  "chance": 0.004,
  "blocks": 1,
  "maxBlocks": 0,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 2500,
  "initialCost": 2500,
  "countBlocksBroken": false,
  "removeBlocks": false,
  "eventStrategy": "NONE",
  "currency": "GEMS",
  "currencyToGive": "money",
  "message": "<gradient:#FF55FF:#AA00AA><bold>ENCHANT </bold></gradient><dark_gray>» </dark_gray><gray>Your <light_purple><bold>Second Hand </bold></light_purple><gray>mined a virtual block for <green><bold>%amount% %currency%</bold></green><gray>.</gray>",
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 38,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<light_purple>Second Hand</light_purple>",
    "material": "PISTON",
    "customModelData": 0,
    "slot": 38,
    "page": 1,
    "description": [
      "<gray>Chance to mine a <white>virtual block</white><gray>,</gray>",
      "<gray>then procs your enchants again.</gray>",
      "<dark_gray>The block is paid out but left standing.</dark_gray>"
    ]
  }
}
```
