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

## Related Pages

- [ranks.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/ranks.yml)
- [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
