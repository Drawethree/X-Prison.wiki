Cluster Bomb throws a timed TNT that explodes into a sphere 2 seconds after impact, breaking every
block in `radius`. As of X-Prison **2026.3.0.3** those blocks are sold (or dropped when auto-sell is
off), count toward mine resets, and the player is told how much they earned.

```json
{
  "class": "dev.drawethree.xprison.enchant.ClusterBombEnchant",
  "id": 101,
  "rawName": "clusterbomb",
  "name": "&cCluster Bomb",
  "enabled": true,
  "increaseCostBy": 150,
  "maxLevel": 100,
  "currency": "GEMS",
  "initialCost": 250,
  "chance": 0.03,
  "radius": 3,
  "currencyToGive": "money",
  "message": "&cCluster Bomb &8» &fBomb armed! &7Taking cover in 2 seconds...",
  "earningsMessage": "<red>Cluster Bomb</red> <dark_gray>»</dark_gray> <white>The blast paid out <green>%amount%</green>!",
  "pickaxeLevelRequired": 1,
  "refund": {
    "enabled": true,
    "guiSlot": 52,
    "guiPage": 1,
    "percentage": 50.0
  },
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "2000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.2
  },
  "gui": {
    "name": "&cCluster Bomb",
    "material": "TNT_MINECART",
    "customModelData": 0,
    "slot": 52,
    "description": [
      "&7&o(( Occasionally drops a timed bomb that",
      "&7&oexplodes in a sphere 2s after impact ))",
      "",
      "&fScales with level:",
      "&f➤ &7Level 1: 0.3%",
      "&f➤ &7Level 100: 30% max chance"
    ]
  }
}
```

### Reward keys

| Key | Meaning |
| --- | --- |
| `currency` | The currency spent to **buy / upgrade** the enchant in the GUI. |
| `currencyToGive` | The currency the player **earns** when the bomb sells the blocks it breaks. Defaults to `money`. Must be a currency defined in `currency.yml`. |
| `message` | Sent the moment the bomb is armed (flavour). Leave empty (`""`) to disable. Raw MiniMessage. |
| `earningsMessage` | Sent after the explosion when the player actually earns something. Supports `%amount%` (formatted earnings) and `%currency%` (currency display name). Leave empty to disable. Raw MiniMessage. |

Earnings honour your per-region sell prices, the player's Fortune, and this enchant's prestige
multiplier — exactly like normal mining. When a player has auto-sell **off**, the broken blocks are
dropped into their inventory instead (and no `earningsMessage` is sent).
