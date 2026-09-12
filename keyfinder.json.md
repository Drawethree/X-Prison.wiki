```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.KeyFinderEnchant",
  "id": 15,
  "rawName": "keyfinder",
  "name": "<blue>Key Finder</blue>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "currency": "GEMS",
  "maxLevel": 250,
  "chance": 0.0002,
  "initialCost": 2500,
  "pickaxeLevelRequired": 1,
  "commands": [
    "cc give physical Coal 1 %player%",
    "cc give physical Iron 1 %player%",
    "cc give physical Gold 1 %player%",
    "cc give physical Diamond 1 %player%",
    "cc give physical Emerald 1 %player%",
    "cc give physical Token 1 %player%",
    "cc give physical Token 2 %player%"
  ],
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 22,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<blue>Key Finder</blue>",
    "material": "TRIPWIRE_HOOK",
    "customModelData": 0,
    "slot": 20,
    "page": 1,
    "description": [
      "<gray>Increases your chance to find</gray>",
      "<gray>crate keys while mining.</gray>"
    ]
  }
}
```

### The `commands` list

`KeyFinderEnchant` reads `commands` as a **plain list of strings** and picks one at random,
with equal probability, on each proc. Repeat a line to make it more likely.

This is **not** the same shape as `custom-enchant.json`, which extends `CommandRewardEnchantBase`
and takes a list of `{ "commands": [...], "chance": N }` objects with explicit weights. Putting
objects in this file makes every proc fail, and putting bare strings in `custom-enchant.json`
stops that enchant loading at all.

`%player%` is replaced with the miner's name. The shipped default targets **CrazyCrates**
(`cc give physical <crate> <n> <player>`); if you run a different crate plugin, rewrite these lines
for it. For **ExcellentCrates**, which is what the OP Prison Server Setup ships, the equivalent is:

```json
  "commands": [
    "crate key give %player% tokenkey 1",
    "crate key give %player% grindkey 1",
    "crate key give %player% normalkey 1",
    "crate key give %player% celestialkey 1"
  ],
```
