# Prestiges

The Prestiges module adds a second progression layer on top of ranks. When a player reaches the final rank (and meets the currency requirement) they can prestige — resetting their rank back to the start and gaining a prestige level. Prestige levels unlock higher enchant prestige tiers and serve as a long-term progression goal.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Rank reset on prestige | Configurable (default: true) |
| Auto prestige | Optional |
| Max prestige | Configurable (default unlimited) |
| Cost scaling | Exponential: base cost × 1.25 per level |
| Leaderboard | Top 10 players by prestige level |

---

## Commands

```
/prestige                           Prestige (costs currency, resets rank)
/maxprestige                        Prestige to highest affordable level
/prestigetop                        View the prestige leaderboard
/setprestige <player> <prestige_id> Admin: set a player's prestige level
/resetprestige <player>             Admin: reset a player's prestige to 0
```

**Aliases:** `/maxprestige` → `/maxp`, `/mp`

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.prestiges.admin` | Admin prestige commands |
| `xprison.prestiges.maxprestige` | Use the `/maxprestige` command |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_prestige%` | Current prestige display prefix (e.g. `[P5]`) |
| `%xprison_prestige_id%` | Current prestige level as a number |

---

## Configuration Tips

**Base cost** — set `base-cost` in `prestiges.yml`. Each subsequent prestige costs `base_cost × 1.25^level`, so costs grow quickly at high levels.

**Unlimited prestiges** — set `unlimited-prestiges: true` to allow players to keep prestiging forever. Disable it and set `max-prestige` to cap progression.

**Per-prestige rewards** — define `commands` under each prestige entry to run console commands when a player reaches that level (e.g. give items, broadcast messages).

**Enchant prestige link** — prestige level determines how many times each pickaxe enchant can be prestiged. Configure the relationship in `enchants.yml`.

---

## Related Pages

- [prestiges.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/prestiges.yml)
- [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks)
- [Rebirths](https://github.com/Drawethree/X-Prison/wiki/Rebirths)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
