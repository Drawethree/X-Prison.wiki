```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.ExplosiveEnchant",
  "id": 9,
  "rawName": "explosive",
  "name": "<green>Explosive</green>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "cooldown": 1,
  "maxLevel": 1000,
  "chance": 0.001,
  "maxBlocks": 0,
  "currency": "GEMS",
  "initialCost": 5000,
  "pickaxeLevelRequired": 1,
  "countBlocksBroken": false,
  "explosionType": "SPHERE",
  "currencyToGive": "MONEY",
  "radius": "2 + (level * 0.008)",
  "maxRadius": 32,
  "message": "<gradient:#FFD700:#FFEA00><bold>ENCHANT</bold></gradient> <dark_gray>» </dark_gray><gray>You got </gray><yellow><bold>%amount% %currency% </bold></yellow><gray>from </gray><red><bold>Explosive </bold></red><gray>activation.</gray>",
  "sounds": true,
  "useEvents": true,
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 19,
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<green>Explosive</green>",
    "material": "TNT",
    "customModelData": 0,
    "slot": 19,
    "page": 1,
    "description": [
      "<gray>Gives a chance to </gray><green>cause explosions</green>",
      "<gray>that destroy nearby blocks while mining.</gray>"
    ]
  }
}
```

Explosive is an **area enchant**, so it also accepts the optional `removeBlocks`, `eventStrategy`
and `maxBlocks` keys — see [Shared area-enchant settings](Enchants#shared-area-enchant-settings).
The `useEvents` key above is the legacy form of `eventStrategy` and still works.

### `radius`, `maxRadius` and `maxBlocks` have to agree

`radius` is an expression in `level`, but the result is **truncated to a whole number** of blocks
before the sphere is built, and it is then clamped to `maxRadius` (itself hard-capped at 32 so a
mistyped formula cannot freeze the server; exceeding it logs one warning and keeps mining).

Two consequences worth checking whenever you retune it:

* **Pick a slope that spans your whole ladder.** With `2 + (level * 0.008)` the radius hits
  `maxRadius: 32` at level 3,750, so on a 10,000-level ladder the top 62 % of levels change nothing.
  Solve `(maxRadius - 2) / maxLevel` for the coefficient instead — for `maxRadius: 8` over 10,000
  levels that is `2 + (level * 0.0006)`.
* **Size `maxBlocks` against the sphere, not the other way round.** A sphere of radius *r* is about
  `4/3 x pi x r^3` blocks: r 8 is ~2,145, r 16 is ~17,000, r 32 is ~137,000. If `maxBlocks` is well
  below that figure the player is shown an explosion far larger than the blocks they are actually
  given, and every level above the point where the sphere passes `maxBlocks` is inert.

Because the radius is an integer, it steps rather than glides: `2 + (level * 0.0006)` moves at
levels 1,667 / 3,334 / 5,000 / 6,667 / 8,334 / 10,000. That is expected - a sphere cannot have a
fractional radius - and it is still six real upgrades spread across the ladder rather than one
upgrade in its first 7 %.
