# Mining Stats

The Mining Stats module shows players a periodic summary of what they earned during their last mining session — blocks broken, currencies gained, and how many times each enchant proc'd. The summary appears automatically at a configurable interval.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Session memory (not persisted to DB) |
| Summary interval | Configurable (default: 60 seconds) |
| Content | Blocks, currencies, enchant procs |
| Display | Chat message with colour-coded sections |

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
