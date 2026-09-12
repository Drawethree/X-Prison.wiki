```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.KeyallsEnchant",
  "id": 18,
  "rawName": "keyalls",
  "name": "<red>Keyalls</red>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 250,
  "chance": 0.0002,
  "initialCost": 2500,
  "currency": "GEMS",
  "pickaxeLevelRequired": 1,
  "commands": [
    "cc giveall physical Token 1",
    "cc giveall physical Token 2",
    "cc giveall physical Coal 1",
    "cc giveall physical Iron 1",
    "cc giveall physical Gold 1"
  ],
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 25,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Keyalls</red>",
    "material": "REDSTONE",
    "customModelData": 0,
    "slot": 25,
    "page": 1,
    "description": [
      "<gray>Grants a chance to distribute</gray>",
      "<gray>crate keys to all online players while mining.</gray>"
    ]
  }
}
```

### The `commands` list

`KeyallsEnchant` reads `commands` as a **plain list of strings** and picks one at random, with
equal probability, on each proc — repeat a line to weight it. It is **not** the weighted
`{ "commands": [...], "chance": N }` object form used by `custom-enchant.json`; mixing the two up
breaks whichever file gets the wrong shape.

Each command should give a key to *everyone online*, not to one player. The shipped default
targets **CrazyCrates** (`cc giveall physical <crate> <n>`). For **ExcellentCrates**, which is what
the OP Prison Server Setup ships, the equivalent takes no player argument:

```json
  "commands": [
    "crate key giveall tokenkey 1",
    "crate key giveall grindkey 1",
    "crate key giveall normalkey 1"
  ],
```
