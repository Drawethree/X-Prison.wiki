# AutoSell

The AutoSell module automatically sells mined blocks from a player's inventory as they mine, turning blocks directly into currency without requiring the player to visit a shop. Players can also manually sell everything in one shot with `/sellall`.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Config (no DB) |
| Auto-enable on join | Configurable (default: true) |
| Currency | Any registered currency (`money`, `tokens`, `gems`, …) |
| Per-region prices | Optional WorldGuard-region overrides, with fallback to global prices |
| Auto-smelt | Optional — smelts drops kept in the inventory (raw ore → ingot); never changes sell prices |
| Earnings action bar | Live "+ amount" feedback while mining/selling |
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

## Setting up sell prices (step by step)

This is the part people most often get wrong, so follow it carefully. All sell prices live in **`autosell.yml`**.

### 1. Global sell prices

Global prices apply everywhere (any world, any region) unless a per-region price overrides them. They go under the **`global-sell-prices`** key:

```yaml
global-sell-prices:
  STONE: 50.0
  COAL_ORE: 100.0
  IRON_ORE: 250.0
  DIAMOND_ORE: 1000.0
```

**Format rules (read these — they prevent 90% of "prices don't work" reports):**

- ✅ The key is **`global-sell-prices`** — *not* `sell-prices`, `sellprices`, or `prices`.
- ✅ Block names must be the **exact uppercase Bukkit material name** (e.g. `DIAMOND_ORE`, `EMERALD_ORE`, `NETHER_GOLD_ORE`). A full list of valid names is the [Bukkit Material enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
- ⚠️ **Variants are different blocks.** `STONE` ≠ `COBBLESTONE`, and `DIAMOND_ORE` ≠ `DEEPSLATE_DIAMOND_ORE`. If you mine deepslate ores, add the `DEEPSLATE_*` entries too.
- ✅ Prices are **plain numbers** — `1000.0`, not `1,000`, `$1000`, or `1k`. No commas, no symbols, no quotes.
- ✅ Indentation is **2 spaces** under the key (YAML uses spaces, never tabs).
- ✅ A price of `0` (or a missing block) means **that block is not sold** — it goes into the player's inventory instead. This is intentional, so unsellable blocks are simply left out.
- 💡 **ItemsAdder blocks** use their `namespace:id` as the key, e.g. `myitems:ruby_ore: 5000.0`.
- 💡 **Nexo blocks** use their id with a **`nexo:` prefix** as the key, e.g. `nexo:sapphire_ore: 5000.0`. (Nexo ids have no namespace, so the prefix is required to tell them apart from vanilla material names.)
- 💡 **Oraxen blocks** use their id with an **`oraxen:` prefix** as the key, e.g. `oraxen:sapphire_ore: 5000.0`. (Like Nexo, the prefix is required because Oraxen ids have no namespace.)

### 2. Currency

Set which currency the proceeds are paid in:

```yaml
currency: "money"
```

The value must match the **internal name** of a registered currency (`money`, `tokens`, `gems`, or a custom one from `currencies.yml`). If it doesn't match any currency, nothing will sell and a warning is logged to console.

### 3. (Optional) Per-region prices

To charge different rates inside specific WorldGuard regions (e.g. a higher-tier mine), add them under **`per-region-sell-prices`**, keyed by the WorldGuard region name:

```yaml
per-region-sell-prices:
  mine_a:
    world: world
    permission: ""          # leave empty for no permission requirement
    items:
      STONE: 75.0
      COAL_ORE: 150.0
```

- ✅ The key is **`per-region-sell-prices`** — *not* `region-sell-prices`.
- ✅ The block list goes under **`items`** — *not* `prices`.
- ✅ `mine_a` must be the exact **WorldGuard region id** (lowercase), and `world` must be the world that region is in.
- 💡 **Fallback to global:** if a player is inside a configured sell-region but the block isn't listed in that region's `items`, it now falls back to your **`global-sell-prices`** automatically. So you only need to list the blocks whose price differs from global.
- Leave it as `per-region-sell-prices: {}` if you only want global prices.

> You can also manage prices in-game with `/sellprice` instead of editing YAML by hand.

---

## Why aren't my blocks selling? (troubleshooting)

If mined blocks land in the inventory instead of being sold, check these in order:

1. **Is the player using a supported pickaxe?** AutoSell only triggers for pickaxes listed under `supported-pickaxes` in `config.yml` (default: `DIAMOND_PICKAXE` and `NETHERITE_PICKAXE`). Mining with any other tool skips AutoSell entirely.
2. **Is `/autosell` enabled** for that player (and do they have `xprison.autosell.toggle`)?
3. **Does the block have a price?** Check the exact material name in `global-sell-prices` (remember `DEEPSLATE_*` variants).
4. **Is the `currency` name valid?** A typo here stops all selling.
5. **Auto-smelt is not the cause.** Sold blocks are priced by the block that was mined, so always price the block itself (`IRON_ORE`), never the smelted item.
6. **Still stuck?** Set `debug-mode: true` in `config.yml` and mine one block — the console logs the resolved sell price for that block and flags it if it's not priced.

---

## Other settings

**Auto-smelt** — when `auto-smelt.enabled: true`, every drop that lands in a player's inventory is converted to its smelted equivalent (per the `auto-smelt.map`). Since 2026.3.2.5 this covers **all** drops: blocks broken by hand, by an area enchant (Explosive, Jackhammer, Nuke, Layer and the AoE enchants from the add-on packs) and by Bombs.

It never changes AutoSell earnings — blocks sold through AutoSell are priced by the block type that was mined and are never turned into items, so keep pricing the raw block (`IRON_ORE`) in `global-sell-prices`. Auto-smelt only matters for players who collect their drops instead of selling them.

```yaml
auto-smelt:
  enabled: true
  map:
    STONE: COBBLESTONE
    IRON_ORE: IRON_INGOT
```

**Auto-enable on join** — when `enable-autosell-automatically: true`, players start with auto-sell active whenever they connect (requires the toggle permission).

**Earnings action bar** — while AutoSell is on, players see a **running session total** of their earnings on the action bar (e.g. `+ $1,250 Money`) that keeps climbing as they mine, refreshed about once per second. When a player stops mining for `reset-after-seconds` (default 3s), the session resets back to 0 so the next mining run starts fresh. Configure under `earnings-actionbar` (`enabled`, `format` with `%price%` / `%currency%`, `flush-ticks`, `reset-after-seconds`).

**Feedback sounds** — success/error sounds (e.g. on `/sellall`) are controlled globally in `config.yml` under the `feedback` section; set `feedback.command-sounds: false` to disable them.

---

## Related Pages

- [autosell.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autosell.yml)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
