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
/prestiges                          Open the Prestiges menu (browse & prestige)
/prestigetop                        View the prestige leaderboard
/setprestige <player> <prestige_id> Admin: set a player's prestige level
/resetprestige <player>             Admin: reset a player's prestige to 0
```

**Aliases:** `/maxprestige` → `/maxp`, `/mp`; `/prestiges` → `/prestigemenu`, `/prestigegui`

---

## Prestiges Menu

`/prestiges` opens a fully configurable menu. In manual mode it shows a paginated list of every prestige (unlocked / current / next / locked); in unlimited-prestige mode it switches to a compact status view with the current prestige, next prestige and a live progress bar. Clicking the next prestige prestiges the player. Configure it under the `gui:` section of [`prestiges.yml`](https://github.com/Drawethree/X-Prison/wiki/prestiges.yml).

---

## The first-prestige confirmation

**Since 2026.3.6.0.** The very first prestige asks for confirmation, showing the player's current
prestige, the one they are about to buy, and what it costs. After that it stays out of the way —
players who prestige regularly are never prompted again.

Configured under `first-prestige-confirm:` in `prestiges.yml`:

| Option | Description |
|--------|-------------|
| `enabled` | Set `false` to remove the prompt entirely |
| `title` | The screen's title |
| `lore` | The body text. Supports `%current%`, `%next%` and `%cost%` |

The cost check runs before the prompt, and nothing is deducted until the player confirms.
`/maxprestige` is unaffected — it never prompts.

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
| `%xprison_prestige_id_formatted%` | Current prestige level in short form (`1.0M` instead of `1,000,000`), using `number-format.suffixes` from `config.yml` |

---

## Configuration Tips

**Base cost** — set `base-cost` in `prestiges.yml`. Each subsequent prestige costs `base_cost × 1.25^level`, so costs grow quickly at high levels.

**Unlimited prestiges** — set `unlimited-prestiges: true` to allow players to keep prestiging forever. Disable it and set `max-prestige` to cap progression.

**Auto prestige** — set `auto-prestige: true` (with `auto-prestige-interval` in seconds) to prestige eligible players automatically. Each pass takes a player who is at max rank and holding enough currency straight to their **highest affordable prestige** (like `/maxprestige`), not just one prestige per interval.

**Since 2026.3.6.2** each player can switch auto prestige off for themselves in `/toggles` (the
entry appears only while `auto-prestige` is on). A player who has never touched it follows
`auto-prestige-default` (`true`). Rename the entry with `auto-prestige-toggle-name`, or deny
`xprison.prestiges.autoprestige` to hide it from a group.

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

---

## Auto-prestige buys the whole jump at once

Auto-prestige works out how many levels the player's balance covers and applies them in one step,
rather than buying a level at a time. A ladder in the millions of prestiges — or far beyond —
resolves instantly. `/prestige add` behaves the same way.

Two things follow from that:

- Milestone rewards under `rewards:` fire for the levels actually crossed.
- `rewards-per-prestige` runs once per **level** by definition, so it is capped at 100 dispatches
  per batch. A jump of a billion levels would otherwise queue a billion console commands.

For a per-level payout that scales to any ladder, use `currency-per-prestige` instead — it pays
`amount x levels` as a single grant:

```yaml
unlimited_prestiges:
  currency-per-prestige:
    enabled: true
    currency: 'prestige_points'
    amount: 0.0000000000015
```

`amount` may be fractional, so it can be tuned for ladders of any size.
