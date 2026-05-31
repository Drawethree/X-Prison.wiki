# Blocks

The Blocks module tracks how many blocks every player has mined over their lifetime on the server. It feeds into leaderboards, milestone rewards, lucky-block triggers, and PlaceholderAPI placeholders.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Leaderboard | Top 10 players by blocks mined |
| Milestones | Configurable reward thresholds |
| Lucky blocks | Configurable chance on specific blocks |

---

## Features

### Milestones
Define block-count thresholds in `block-rewards.yml`. When a player crosses a threshold a list of commands is executed (e.g. `give tokens`, broadcast, etc.).

### Lucky Blocks
Certain blocks can be marked as "lucky." When a player mines one there is a configurable chance that extra reward commands fire. Set lucky blocks under the `lucky-blocks` section in `block-rewards.yml`.

### Top Blocks
Players can view the global top-10 mining leaderboard. The list resets on a weekly schedule if `weekly-reset` is enabled.

---

## Commands

```
/blocks [player]          View blocks mined (own or another player)
/blockstop                View top-10 blocks leaderboard
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.blocks.admin` | Admin block management commands |
| `xprison.blocks.other` | View another player's block count |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_blocks%` | Total blocks mined, formatted (e.g. 1.2M) |
| `%xprison_blocks_2%` | Total blocks mined, raw number |
| `%xprison_blocks_3%` | Total blocks mined, short format |

---

## Related Pages

- [block-rewards.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/block-rewards.yml)
- [blocks.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/blocks.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
