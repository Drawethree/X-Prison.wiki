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
  "maxBlocks": 0,
  "initialCost": 2500,
  "pickaxeLevelRequired": 1,
  "removeBlocks": true,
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
    "guiPage": 1,
    "percentage": 35.0
  },
  "gui": {
    "name": "<red>Nuke</red>",
    "material": "TNT",
    "customModelData": 0,
    "slot": 29,
    "page": 1,
    "description": [
      "<gray>Unleashes a massive explosion,</gray>",
      "<gray>breaking your entire mine instantly.</gray>"
    ]
  }
}
```

Nuke ships `removeBlocks: true`, so it does what its description says: it clears the mine and the
blocks it pays for are gone. Set `removeBlocks: false` to run it **reward-only** instead - it then
pays out for the whole mine while destroying nothing, which is by far its cheapest mode but also
means the payout costs the mine nothing at all. Do that only deliberately.

As an **area enchant** it also accepts `eventStrategy` and `maxBlocks` - see
[Shared area-enchant settings](Enchants#shared-area-enchant-settings). The `useEvents` key above is
the legacy form of `eventStrategy`; note that if you set `removeBlocks: false` the strategy is
forced to `NONE`, so `useEvents: true` has no effect while block removal is off.
