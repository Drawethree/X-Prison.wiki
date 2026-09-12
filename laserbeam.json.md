```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.LaserBeamEnchant",
  "id": 26,
  "rawName": "laser",
  "name": "<red>Laser</red>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 1000,
  "chance": 0.0002,
  "maxBlocks": 0,
  "initialCost": 10000,
  "pickaxeLevelRequired": 1,
  "currency": "GEMS",
  "beamLength": 3,
  "countBlocksBroken": false,
  "message": "<gradient:#FFD700:#FFEA00><bold>ENCHANT</bold></gradient> <dark_gray>» </dark_gray><gray>You got <yellow><bold>%amount% %currency%</bold></yellow> <gray>from <red><bold>Laser </bold></red>activation.</gray>",
  "useEvents": true,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 21,
    "guiPage": 1,
    "percentage": 30.0
  },
  "gui": {
    "name": "<red>Laser</red>",
    "material": "REDSTONE",
    "customModelData": 0,
    "slot": 23,
    "page": 1,
    "description": [
      "<gray>Shoots a powerful laser in the direction</gray>",
      "<gray>you're mining, breaking blocks instantly.</gray>",
      "<gray>Increases in strength and frequency as it levels up.</gray>"
    ]
  }
}
```

Laser Beam is an **area enchant**, so it also accepts the optional `removeBlocks`, `eventStrategy`
and `maxBlocks` keys — see [Shared area-enchant settings](Enchants#shared-area-enchant-settings).
The `useEvents` key above is the legacy form of `eventStrategy` and still works.

### `beamLength` scales with level, then stops at 100 blocks

The beam is `beamLength x level` blocks long, **hard-clamped at 100**. The clamp is not
configurable, and `beamLength` is read as a whole number, so a formula cannot be used here.

That means `beamLength` really sets *how quickly the beam finishes growing*, not how long it ends up:

| `beamLength` | full 100-block beam at level |
|---:|---:|
| 3 | 34 |
| 10 | 10 |
| 25 | 4 |

On a long ladder the practical effect is that "increases in strength as it levels up" is true for a
few dozen levels and then only the proc chance keeps rising. If your enchant description promises
growing strength across the whole ladder, either say so honestly or move the growth into `chance`.
