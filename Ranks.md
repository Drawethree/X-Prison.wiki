# Ranks

The Ranks module provides classic prison rank progression. Players spend currency to advance through a sequence of named ranks, each with its own prefix and cost. Optional auto-rankup lets players move through multiple ranks in one click.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Currency | Configurable per server (default: money) |
| Auto rankup | Optional, enabled in `ranks.yml` |
| Max rankup | Jump straight to the highest affordable rank |
| Rank commands | Per-rank commands execute on rankup |

---

## Commands

```
/rankup                         Rank up to the next rank
/maxrankup                      Rank up to the highest rank you can afford
/ranks                          Open the Ranks menu (browse all ranks & rank up)
/setrank <player> <rank_id>     Admin: set a player's rank
```

**Aliases:** `/maxrankup` → `/mru`, `/ranks` → `/ranksmenu`, `/rankgui`

---

## Ranks Menu

`/ranks` opens a paginated, fully configurable menu listing every rank. Each rank is shown as **unlocked**, **current**, **next**, or **locked** with its cost, and clicking the next rank ranks the player up. Customise the title, size, slots, materials, names and lore under the `gui:` section of [`ranks.yml`](https://github.com/Drawethree/X-Prison/wiki/ranks.yml).

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.ranks.admin` | Admin rank commands (setrank) |
| `xprison.ranks.maxrankup` | Use the `/maxrankup` command |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_rank%` | Current rank display prefix |
| `%xprison_next_rank%` | Next rank display prefix |
| `%xprison_next_rank_cost%` | Cost of the next rank, formatted |
| `%xprison_next_rank_cost_raw%` | Cost of the next rank, raw number |
| `%xprison_next_rank_cost_formatted%` | Cost of the next rank, short format (1M, 1B…) |
| `%xprison_next_rank_base_cost%` | Cost of the next rank before cost scaling |
| `%xprison_rank_cost_multiplier%` | Rank cost multiplier from the player's prestige/rebirth |
| `%xprison_rankup_progress%` | Progress toward next rank as a percentage |
| `%xprison_rankup_progress_bar%` | Visual progress bar |

---

## Configuration Tips

**Defining ranks** — each rank entry in `ranks.yml` has an `id`, `prefix`, `cost`, and an optional list of `commands` to execute (e.g. to grant LuckPerms permissions).

**Rank order** — ranks are evaluated in the order they appear in the config. Ensure costs increase monotonically so `/maxrankup` works predictably.

**Auto rankup** — when `auto-rankup: true`, the plugin checks on the configured interval (default every 2 seconds) whether the player can afford another rank and ranks them up automatically. Each pass ranks the player up to the **highest rank they can currently afford** (like `/rankup max`), not just a single rank per interval. Disable it if you prefer a manual flow.

**Since 2026.3.6.2** each player can switch auto rankup off for themselves in `/toggles` (the entry
appears only while `auto-rank-up` is on). A player who has never touched it follows
`auto-rank-up-default` (`true`). Rename the entry with `auto-rank-up-toggle-name`, or deny
`xprison.ranks.autorankup` to hide it from a group.

**Title animation** — a configurable title is shown on rankup. Customise the text, fade-in, stay, and fade-out times in `ranks.yml`.

---

## Rank Cost Scaling

*Since 2026.3.8.3.* By default a rank costs the same every time a player climbs the ladder, so a
player on their fifth rebirth pays exactly what a brand-new player pays. The `cost-scaling` section
of `ranks.yml` multiplies every rank's `Cost` by a factor derived from the player's current prestige
and rebirth, so each cycle costs more than the last.

```yaml
cost-scaling:
  enabled: false
  formula: '1 + (prestige * 0.02) + (rebirth * 0.5)'
  max-multiplier: 1000.0
```

| Key | Meaning |
|-----|---------|
| `enabled` | Off by default. Existing servers see no change until it is switched on. |
| `formula` | Expression producing the multiplier. Variables: `prestige`, `rebirth`. Leave blank to disable. |
| `max-multiplier` | Hard ceiling on the resolved multiplier. |

**Example formulas**

| Formula | Effect |
|---------|--------|
| `1 + (prestige * 0.02) + (rebirth * 0.5)` | +2% per prestige, +50% per rebirth (linear) |
| `1.05 ^ prestige` | Compounding 5% per prestige |
| `1 + (rebirth * 2)` | Rebirth only — each rebirth triples, quadruples… the ladder |

**How it behaves**

- The multiplier is **never below 1.0**, so a rank can never cost less than the `Cost` written in
  the config, even if the formula would return a smaller number.
- The result is clamped to `max-multiplier`. This matters on an unlimited-prestige ladder: a
  compounding formula would otherwise reach a price no player could ever pay.
- The scaled cost is rounded to whole units.
- Ranks with `Cost: 0` stay free.
- If the Prestiges or Rebirths module is disabled, that variable is simply `0`.
- A formula that fails to parse falls back to a multiplier of 1.0 rather than breaking rankups.

**What it does not affect** — prestige costs and rebirth requirements are untouched. Those already
scale on their own through `increase_cost` in [`prestiges.yml`](https://github.com/Drawethree/X-Prison/wiki/prestiges.yml)
and each rebirth's own `requirements` block.

The `next` and `locked` rank items in the `/ranks` menu, and the `not_enough_currency` message, all
show the scaled price. `%base_cost%` and `%multiplier%` are available in both if you want to show
players the original price alongside what they are paying.

`/xprison simulate ranks` analyses the configured ladder rather than a specific player, so it
reports base costs and prints a notice when cost scaling is active.

---

## Related Pages

- [ranks.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/ranks.yml)
- [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
