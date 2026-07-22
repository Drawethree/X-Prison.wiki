# Blocks

The Blocks module tracks how many blocks every player has mined over their lifetime on the server. It feeds into leaderboards, milestone rewards, lucky-block triggers, and PlaceholderAPI placeholders.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Leaderboard | Top 10 players by blocks mined |
| Milestones | Configurable reward thresholds |
| Lucky blocks | Reward commands fired when a specific block type is mined |

---

## Features

### Milestones
Define block-count thresholds in `block-rewards.yml`. When a player crosses a threshold a list of commands is executed (e.g. `give tokens`, broadcast, etc.).

### Lucky Blocks
Mark specific block types as "lucky" in the `lucky-blocks` section of `blocks.yml`. Whenever a player mines a block of that type, the listed console commands run, with `%player%` replaced by their name. Make a block feel "lucky" by including it only rarely in your mine's block composition.

```yaml
lucky-blocks:
  SPONGE:
    - tokens give %player% 1000
  DIAMOND_BLOCK:
    - tokens give %player% 5000
    - broadcast %player% hit a diamond lucky block!
```

- Use the **Bukkit material name** (e.g. `DIAMOND_BLOCK`, not `DIAMONDBLOCK`). An invalid or unsupported name is skipped with a clear console warning and does **not** stop your other lucky blocks from working.
- You can safely add or edit lucky blocks while the server is running — your changes are kept across restarts. Run `/xprison reload blocks` or restart the server to apply them.

### Top Blocks
Players can view two leaderboards: all-time (`/blockstop`) and weekly (`/blockstopweekly`). How many
players each lists is set by `top_players_amount` in `blocks.yml`, and the layout of both is fully
templated (`blocks-top-format` / `blocks-top-weekly-format`).

**How the weekly reset actually works:** `blocks.yml` holds `next-reset-weekly`, a timestamp. The
module checks it **once, when the server starts** - if that time has passed, the weekly leaderboard
resets and the timestamp moves forward seven days. There is no background timer, so a server that
stays up for weeks will not reset on its own; run `/blockstopweeklyreset` to reset it immediately
(which also re-arms the timestamp).

---

## Commands

```
/blocks [player]                              View blocks mined (own or another player)
/blockstop                                    View the all-time blocks leaderboard
/blockstopweekly                              View the weekly blocks leaderboard
/blocksadmin <add|set|remove> <player> <n>    Edit a player's block count
/blockstopweeklyreset                         Reset the weekly leaderboard now
```

**Aliases:** `/blocksa` for `/blocksadmin`, `/blockstopw` for `/blockstopweekly`. The aliases for
`/blockstop` are configurable via `blocks-top-command-aliases` in `blocks.yml`.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.blocks.admin` | Admin block management commands |
| `xprison.blocks.other` | View another player's block count |

---

## Other Settings

| Key | Default | Description |
|-----|---------|-------------|
| `blocks-command-cooldown` | `5` | Seconds a player must wait between `/blocks <player>` lookups |
| `top_players_amount` | `10` | How many players each leaderboard lists |
| `player_data_save_interval` | `10` | Minutes between block-count saves to the database |

---

## PlaceholderAPI

All of these resolve for offline players too.

| Placeholder | Returns |
|-------------|---------|
| `%xprison_blocks%` | Total blocks mined, comma-separated (`1,234,567`) |
| `%xprison_blocks_2%` | Same as above |
| `%xprison_blocks_1%` | Total blocks mined, raw number (`1234567`) |
| `%xprison_blocks_3%` | Total blocks mined, short format (`1.2M`) |
| `%xprison_blocks_weekly%` | Blocks mined this week, comma-separated |
| `%xprison_blocks_weekly_2%` | Same as above |
| `%xprison_blocks_weekly_1%` | Blocks mined this week, raw number |
| `%xprison_blocks_weekly_3%` | Blocks mined this week, short format |

---

## Related Pages

- [block-rewards.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/block-rewards.yml)
- [blocks.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/blocks.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
