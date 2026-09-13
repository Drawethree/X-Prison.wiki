```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.VirtualHandEnchant",
  "id": 30,
  "rawName": "secondhand",
  "name": "<light_purple>Second Hand</light_purple>",
  "enabled": true,
  "chance": 0.00004,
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
    "guiSlot": 30,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<light_purple>Second Hand</light_purple>",
    "material": "HOPPER",
    "customModelData": 0,
    "slot": 30,
    "page": 1,
    "description": [
      "<gray>Has a chance to mine a virtual block,</gray>",
      "<gray>proccing your enchants again.</gray>",
      "<gray>The block is paid out but left standing.</gray>"
    ]
  }
}
```
