```json
{
  "class": "dev.drawethree.xprison.enchants.model.impl.NukeEnchant",
  "id": 21,
  "rawName": "nuke",
  "name": "<red>Nuke</red>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 1000,
  "chance": 0.0002,
  "initialCost": 2500,
  "pickaxeLevelRequired": 1,
  "removeBlocks": false,
  "countBlocksBroken": false,
  "useEvents": true,
  "currency": "GEMS",
  "currencyToGive": "TOKENS",
  "message": "<gradient:#FFD700:#FFEA00><bold>ENCHANT </bold></gradient><dark_gray>» </dark_gray><gray>You got <yellow><bold>%amount% %currency%</bold></yellow> <gray>from <red><bold>Nuke </bold></red>activation.</gray>",
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "refund": {
    "enabled": true,
    "guiSlot": 29,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Nuke</red>",
    "material": "TNT",
    "customModelData": 0,
    "slot": 29,
    "description": [
      "<gray>Unleashes a massive explosion,</gray>",
      "<gray>breaking your entire mine instantly.</gray>"
    ]
  }
}
```

Nuke ships **reward-only** (`removeBlocks: false`): it pays out for the whole mine but destroys
nothing, which is by far its cheapest mode. Set `removeBlocks: true` to make it actually clear the
mine.

As an **area enchant** it also accepts `eventStrategy` and `maxBlocks` — see
[Shared area-enchant settings](Enchants#shared-area-enchant-settings). The `useEvents` key above is
the legacy form of `eventStrategy`; note that while `removeBlocks` is `false` the strategy is forced
to `NONE`, so `useEvents: true` has no effect until you enable block removal.
