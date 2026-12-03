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
| `item-name` | Name of the info item in the middle of the screen. Leave it unset to reuse `title`. Set it when your title uses resource-pack font glyphs (e.g. a textured menu background), so the glyph does not appear in the item's tooltip |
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
| `%xprison_rebirth_id_formatted%` | Current rebirth level in short form, using `number-format.suffixes` from `config.yml` |

---

## Automatic rebirth

**Since 2026.3.6.2.** A player at max prestige has nothing left to buy until they rebirth, and it is
easy to miss that. Two settings close that gap:

- **The hint.** The moment a player reaches the highest prestige, they are told they can rebirth.
  Auto-prestige already stops there, so the message is what tells them why. Edit it under
  `messages.max_prestige_rebirth` in `prestiges.yml`, or set it to `''` to turn it off. It is only
  sent while the Rebirths module is on and the player still has a rebirth left.
- **The automatic rebirth.** Set `auto-rebirth: true` in `rebirths.yml` and players are reborn as
  soon as they meet every requirement of their next rebirth, checked every `auto-rebirth-interval`
  seconds (default `5`). The confirmation screen is skipped for an automatic rebirth, so leave this
  **off** if you want players to choose the moment themselves — rebirth resets rank and prestige.
- **The player's own switch.** While `auto-rebirth` is on, every player gets an **Auto Rebirth**
  entry in `/toggles` and can opt out. Players who have never touched it follow
  `auto-rebirth-default` (`true`); rename the entry with `auto-rebirth-toggle-name`, or deny
  `xprison.rebirth.autorebirth` to hide it from a group.

```yaml
auto-rebirth: false
auto-rebirth-interval: 5
```

---

## Configuration Tips

**Defining rebirth tiers** — `rebirths:` is keyed by rebirth id. Each tier has a `prefix`, a list of
`requirements`, and a `rewards.commands` list run from console when the player rebirths:

```yaml
rebirths:
  '1':
    prefix: "<gradient:#FF0000:#FF6600><bold>R1</bold></gradient>"
    requirements:
      - type: rank
        enabled: true
        value: 26          # player must be at rank 26 or higher
      - type: prestige
        enabled: true
        value: 10          # player must have prestige 10 or higher
      - type: currency
        enabled: true
        currency: money
        value: 10000000    # player must pay 10,000,000 money
    rewards:
      commands:
        - "xprison broadcast %player% has completed Rebirth 1!"
```

**Multiple currency costs** — you can require more than one currency at once by listing several
`type: currency` entries, each with its own `currency` and `value`.

**`enabled: false` switches a requirement off completely.** A disabled requirement is not checked
when deciding whether a player may rebirth, and it is not applied when they do. Versions up to
2026.3.6.0 still applied it: a switched-off currency cost was deducted and a switched-off rank or
prestige requirement still reset the player. Keep the entry with `enabled: false` if you want it as
a template to turn on later; it now costs the player nothing.

**Rank requirements need the Ranks module.** If you run `modules.ranks: false` — common on servers
built around private mines — leave every `type: rank` requirement at `enabled: false`. A rank
requirement that is still enabled with Ranks off is reported as a config problem for that one
rebirth on startup; the rest of the module, and every other rebirth, loads normally.

**Gradient prefixes** — rebirth prefixes support MiniMessage formatting, including gradients, for visually distinct tiers.

---

## Related Pages

- [rebirths.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/rebirths.yml)
- [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges)
- [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
