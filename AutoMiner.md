# AutoMiner

The AutoMiner module lets players earn income while AFK mining inside an auto-miner region. Instead of running fixed reward commands, it **simulates real mining**: each cycle it "mines" blocks from a configurable block pool and sells them through your real economy — so **AutoSell prices, pickaxe enchants and rank/global/personal multipliers all apply**, exactly as if the player were mining by hand. Players upgrade their AutoMiner through **tiers** for better output.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Region-based | Yes — each region defines its own block pool |
| Gate | Players need AutoMiner **time** (seconds) **and** must hold a supported pickaxe while standing in the region |
| Progression | Configurable upgrade **tiers** (blocks per cycle, reward multiplier, cycle speed) |
| Reward source | Simulated mining → AutoSell prices + enchants + multipliers |
| Stats | Lifetime blocks mined & money earned, persisted per player |

---

## How it works

1. A player has AutoMiner **time** (granted by an admin, sold in a store, vote rewards, etc.).
2. While they stand in an AutoMiner region holding a supported pickaxe, their time counts down.
3. Every `reward-period` seconds (defined by their **tier**), the AutoMiner picks `blocks-per-cycle` blocks from the region's weighted block pool, prices them with your AutoSell prices, applies the tier's reward multiplier, and deposits the income through the normal currency pipeline — triggering reward-multiplier enchants and active multipliers.
4. The pickaxe's blocks-broken counter is incremented, so it keeps levelling up.
5. Players upgrade their tier in the **`/autominer` GUI** to mine more blocks per cycle, faster, with a higher multiplier.

> **Tip:** Because income is based on AutoSell prices, make sure the materials in each region's `blocks` pool have sell prices configured in `autosell.yml`.

---

## The `/autominer` GUI

Opening `/autominer` shows a hub with:

- **Status** — time left, current tier, whether you're in a mining region, and estimated income per cycle.
- **Statistics** — lifetime blocks mined and money earned.
- **Upgrade** — preview of the next tier and its cost; click to upgrade.

---

## Seeing what an upgrade buys

**Since 2026.3.6.0.** The upgrade item in the `/autominer` GUI prints the gain next to each number,
so a player can tell what they are paying for without remembering their current tier:

```
Blocks / cycle: 40 (+15)
Reward multiplier: x2.5 (+0.5)
Cycle speed: every 4s (-2s)
```

Three placeholders drive that, alongside the existing `%next_*%` ones:

| Placeholder | Returns |
|-------------|---------|
| `%blocks_per_cycle_delta%` | Change in blocks per cycle, signed |
| `%reward_multiplier_delta%` | Change in reward multiplier, signed |
| `%reward_period_delta%` | Change in cycle length, signed |

They are all configurable on the upgrade item's lore in `autominer.yml`.

---

## Commands

```
/autominer                              Open the AutoMiner GUI (status, stats, upgrades)
/aam give <player> <time> <unit>        Admin: add AutoMiner time (unit = DAYS/HOURS/MINUTES/SECONDS)
/aam remove <player> <time> <unit>      Admin: remove AutoMiner time
/aam settier <player> <tier>            Admin: set a player's AutoMiner tier
/aam resetstats <player>                Admin: reset a player's AutoMiner stats
```

`/adminautominer` is an alias of `/aam`.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.autominer.admin` | Admin commands (give/remove time, settier, resetstats) |
| `xprison.autominer.info` | Open `/autominer` |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_autominer_time%` | Time remaining, human-readable (e.g. `1h 23m 45s`; zero units omitted, labels from `time.duration-units` in `config.yml`) |

---

## Configuration

See [autominer.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autominer.yml) for the full file. Key sections:

- **`tiers`** — define your upgrade tiers (`blocks-per-cycle`, `reward-multiplier`, `reward-period`, `upgrade-cost`, `upgrade-currency`, icon & display name). The highest tier is the cap; the lowest is the starting tier.
- **`auto-miner-regions.<region>.blocks`** — a weighted pool of blocks the region mines. Weights are relative (they need not total 100).
- **`settings.earning-currency`** — currency used when AutoSell can't provide one.
- **`settings.run-legacy-commands`** — keep running a region's old `rewards` console commands each cycle (off by default; regions with no `blocks` pool always run their commands for backwards compatibility).

### Backwards compatibility

Old configs keep working: a region without a `blocks` pool still runs its legacy `rewards` commands, and if no `tiers` section is present a default tier is used. Existing player data is migrated automatically — new tier/stats columns are added to the database on startup.

---

## Related Pages

- [autominer.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autominer.yml)
- [AutoSell](https://github.com/Drawethree/X-Prison/wiki/AutoSell)
- [Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
