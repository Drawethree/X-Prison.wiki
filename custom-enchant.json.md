> **💡 ItemsAdder icon:** The `gui.material` field accepts an ItemsAdder custom item by its `namespace:id` — e.g. `"material": "mypack:ruby_gem"` — instead of a vanilla material name. If ItemsAdder isn't installed or the id is unknown, the icon falls back to the item's `BARRIER` default and logs a warning.

```json
{
  "class": "dev.drawethree.xprison.enchants.model.CommandRewardEnchantBase",
  "id": 999,
  "rawName": "custom-enchant-1",
  "name": "<yellow>Your Custom Enchant</yellow>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 1000,
  "chance": 2.5e-05,
  "initialCost": 1000,
  "pickaxeLevelRequired": 1,
  "currency": "GEMS",
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 34,
    "guiPage": 1,
    "percentage": 50.0
  },
  "gui": {
    "name": "<yellow>Your Custom Enchant</yellow>",
    "material": "COMMAND_BLOCK",
    "customModelData": 0,
    "slot": 34,
    "page": 1,
    "description": [
      "<gray>This is your custom enchant!</gray>",
      " ",
      "<gray>This enchant executes commands based on a given chance.</gray>",
      " ",
      "<gray>You can create as many as you want of these</gray>",
      "<gray>by copying the custom-enchant.json</gray>",
      "<gray>renaming it, and modify it to your liking!</gray>"
    ]
  },
  "commands": [
    {
      "commands": [
        "money give %player% 1000"
      ],
      "chance": 33
    },
    {
      "commands": [
        "tokens give %player% 1000"
      ],
      "chance": 33
    },
    {
      "commands": [
        "gems give %player% 1000"
      ],
      "chance": 33
    }
  ]
}
```
