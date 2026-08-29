# Rebirths

Rebirths are a third progression layer beyond ranks and prestiges. A player who meets all the requirements for a rebirth tier can rebirth — gaining a rebirth prefix and any configured rewards. Requirements can combine minimum rank, minimum prestige, and currency costs.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Requirements | Rank, prestige, and/or currency (any combination) |
| Rewards | Console commands executed on rebirth |
| Prefix | Configurable per rebirth tier (e.g. `R1`, `R2`) |

---

## Commands

```
/rebirth                            Attempt a rebirth
/rebirth info                       View your current rebirth status and requirements
/rebirths                           Open the Rebirths menu (browse & rebirth)
/rebirth set <player> <rebirth_id>  Admin: set a player's rebirth level
/rebirth reset <player>             Admin: reset a player to rebirth 0
```

**Aliases:** `/rebirths` → `/rebirthmenu`, `/rebirthgui`

---

## Rebirths Menu

`/rebirths` opens a paginated, fully configurable menu listing every rebirth tier. Each tier's requirements are listed and ticked **green when met / red when not**, and eligible players can rebirth with a click. Customise it under the `gui:` section of [`rebirths.yml`](https://github.com/Drawethree/X-Prison/wiki/rebirths.yml).

---

## The confirmation screen

**Since 2026.3.6.0.** Rebirthing resets rank and prestige, and there is no way back — so a player
now sees exactly what they are trading before it happens. The screen shows their current rebirth,
the one they are about to get, and a plain warning.

It is configured under `confirm:` in `rebirths.yml`:

| Option | Description |
|--------|-------------|
| `enabled` | Set `false` to rebirth immediately with no prompt, as older versions did |
| `title` | The screen's title |
| `lore` | The body text. `%current%` is their rebirth now, `%next%` the one they would get |

Requirements are still checked *before* the prompt appears, so a player who cannot afford a rebirth
gets the usual failure message rather than a confirmation they cannot complete. Nothing is charged
until they click yes.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.rebirth.admin` | Admin rebirth commands (set, reset) |
| `xprison.rebirth.command.info` | Use the info subcommand |
| `xprison.rebirth.command.set` | Use the set subcommand |
| `xprison.rebirth.command.reset` | Use the reset subcommand |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_rebirth%` | Current rebirth display prefix (e.g. `[R2]`) |
| `%xprison_rebirth_id%` | Current rebirth level as a number |

---

## Configuration Tips

**Defining rebirth tiers** — each entry in `rebirths.yml` has an `id` and a `requirements` block. Requirements can include:

```yaml
rebirths:
  - id: 1
    prefix: "<gradient:#FF0000:#FF6600>[R1]</gradient>"
    requirements:
      min-rank: 26         # player must be at rank 26 or higher
      min-prestige: 10     # player must have prestige 10 or higher
      money: 1000000       # player must spend 1,000,000 money
    commands:
      - "broadcast %player% has completed Rebirth 1!"
```

**Multiple currency costs** — you can require more than one currency at once by listing multiple currency entries under `requirements`.

**Gradient prefixes** — rebirth prefixes support MiniMessage formatting, including gradients, for visually distinct tiers.

---

## Related Pages

- [rebirths.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/rebirths.yml)
- [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges)
- [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
