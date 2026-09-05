> **💡 ItemsAdder icon:** The `gui.material` field accepts an ItemsAdder custom item by its `namespace:id` — e.g. `"material": "mypack:ruby_gem"` — instead of a vanilla material name. If ItemsAdder isn't installed or the id is unknown, the icon falls back to the item's `BARRIER` default and logs a warning.

```json
{
  "class": "dev.drawethree.xprison.enchants.model.CurrencyRewardEnchantBase",
  "id": 998,
  "rawName": "custom-currency-enchant-1",
  "name": "<yellow>Currency Finder</yellow>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 1500,
  "chance": 1.0,
  "amountToGive": "level * 1000",
  "currency": "TOKENS",
  "initialCost": 20,
  "pickaxeLevelRequired": 1,
  "currencyToGive": "MONEY",
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "5000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.25
  },
  "refund": {
    "enabled": true,
    "guiSlot": 35,
    "guiPage": 1,
    "percentage": 40.0
  },
  "gui": {
    "name": "<yellow>Currency Finder</yellow>",
    "material": "SUNFLOWER",
    "slot": 33,
    "page": 1,
    "description": [
      "<gray>This is your custom currency finder enchant!</gray>",
      " ",
      "<gray>This enchant gives currency to player based on a given chance.</gray>",
      " ",
      "<gray>You can create as many as you want of these</gray>",
      "<gray>by copying the custom-currency-enchant.json</gray>",
      "<gray>renaming it, and modify it to your liking!</gray>"
    ]
  }
}
```
