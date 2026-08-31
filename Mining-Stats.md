# Mining Stats

The Mining Stats module shows players what they earn while mining in two ways: a periodic **chat summary** (blocks broken, currencies gained, enchant procs) and an optional **live action-bar HUD** that shows real-time earning rates just above the hotbar.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Session memory (not persisted to DB) |
| Summary interval | Configurable (default: 60 seconds) |
| Content | Blocks, currencies, enchant procs |
| Display | Chat summary + optional live action-bar HUD |

---

## How It Works

Every time a player mines a block, the module accumulates:
- **Blocks broken** — total blocks since the last summary
- **Currency earned** — amounts per currency type
- **Enchant procs** — how many times each enchant activated

After the configured interval, a formatted summary is sent to the player's chat and the counters reset.

**Example summary:**
```
─────────────────────────────────
  Mining Summary (last 60s)
─────────────────────────────────
  Blocks mined: 1,482
  ➤ Tokens: 24,500
  ➤ Gems: 3,200
  • Token Finder  x312
  • Explosive     x88
─────────────────────────────────
```

---

## Live Mining HUD

The HUD is an optional, continuously-refreshing **action bar** (the line just above the hotbar) shown to players while they are actively mining. Where the chat summary is a once-a-minute recap, the HUD shows **live rates** that update every second and smoothly fade out a few seconds after the player stops mining.

Configure it in the `mining-hud` section of `mining-stats.yml`. It is **enabled by default**, in the plugin's own defaults and in both the Casual Prison and OP Prison setup bundles - so if you are upgrading and do not want it, set `mining-hud.enabled: false`.

**Example line:**
```
✦ $11.84T   $49.24T/m   ✪21.28T/m   ✧54.78B/m   20 BPS
```

### Placeholders

Compose the `format` line from any mix of these built-in placeholders (resolved by X-Prison — no PlaceholderAPI required), any **PlaceholderAPI** placeholder, and MiniMessage / `&` colour codes:

| Placeholder | Meaning |
|-------------|---------|
| `%blocks_per_sec%` | Blocks broken per second (BPS) |
| `%blocks_per_min%` | Blocks broken per minute |
| `%<currency>_per_min%` | Earning rate per minute for a currency, e.g. `%money_per_min%`, `%tokens_per_min%`, `%gems_per_min%` |
| `%balance_<currency>%` | Current balance for a currency, e.g. `%balance_money%`, `%balance_tokens%`, `%balance_gems%` |
| `%xprison_prestige_id%` | Current prestige level (number) — via **PlaceholderAPI** |
| `%xprison_prestige%` | Current prestige prefix (as configured) — via **PlaceholderAPI** |
| any other `%...%` | Passed through to **PlaceholderAPI**, e.g. `%vault_eco_balance%`, `%luckperms_prefix%` |

Currency values already include that currency's own prefix (`$` / `✪` / `✧`) and short format (`T`/`B`/`M`), so you don't need to add them yourself.

### Settings

| Key | Default | Description |
|-----|---------|-------------|
| `mining-hud.enabled` | `true` | Turn the HUD on/off |
| `mining-hud.refresh-ticks` | `20` | How often the HUD redraws, in ticks (20 = 1s) |
| `mining-hud.window-seconds` | `60` | Rolling window used for the per-minute rates |
| `mining-hud.bps-window-seconds` | `1` | Rolling window used for the BPS figure |
| `mining-hud.show-while-mining-seconds` | `5` | Hide the HUD this many seconds after the last block |
| `mining-hud.parse-papi` | `true` | Resolve PlaceholderAPI placeholders in the format |
| `mining-hud.format` | *(see config)* | The HUD line |

> ⚠️ **Action-bar conflict:** AutoSell has its own earnings action bar (`earnings-actionbar` in `autosell.yml`). If you enable the mining HUD, set `earnings-actionbar.enabled: false` so the two features don't fight over the same line.

---

## Commands

The Mining Stats module has no player-facing commands. The summary is displayed automatically.

---

## Permissions

No special permissions required.

---

## Configuration Tips

**Enable/disable** — set `mining-summary.enabled: true/false` in `mining-stats.yml`.

**Interval** — change `mining-summary.duration` (seconds). At `60` the summary fires once per minute while the player is actively mining.

**Message format** — customise the header, per-currency line, and per-enchant line templates in `mining-stats.yml`. Supports MiniMessage colour tags.

---

## Related Pages

- [mining-stats.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/mining-stats.yml)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks)
