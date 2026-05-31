# AutoSell

The AutoSell module automatically sells mined blocks from a player's inventory as they mine, turning blocks directly into currency without requiring the player to visit a shop. Players can also manually sell everything in one shot with `/sellall`.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Config (no DB) |
| Auto-enable on join | Configurable (default: true) |
| Currency | Configurable per-region or global fallback |
| Auto-smelt | Optional (e.g. convert raw ore → ingot before pricing) |
| Full-inventory alert | Title + chat notification when inventory is full |

---

## Commands

```
/autosell           Toggle auto-sell on or off
/sellall            Sell every sellable block in your inventory immediately
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.autosell.toggle` | Toggle auto-sell with `/autosell` |
| `xprison.autosell.admin` | Admin auto-sell commands |
| `xprison.sellall` | Use the `/sellall` command |

---

## Configuration Tips

**Sell prices** — defined under `sell-prices` in `autosell.yml`. Each entry maps a block material to a price:

```yaml
sell-prices:
  STONE: 50.0
  COAL_ORE: 100.0
  IRON_ORE: 250.0
```

**Per-region prices** — you can override global prices for specific WorldGuard regions under `region-sell-prices`. Useful for mines of different tiers charging different rates.

**Auto-smelt** — when enabled, raw ore materials are converted to their smelted equivalent before the price lookup. Useful when you want to price smelted ingots instead of raw ores.

**Currency** — set `currency` to the internal name of any registered currency (`money`, `tokens`, `gems`, or a custom one).

**Auto-enable on join** — when `enable-autosell-on-join: true`, players always start with auto-sell active whenever they connect.

---

## Related Pages

- [autosell.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autosell.yml)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
