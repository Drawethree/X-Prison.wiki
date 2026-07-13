# Pickaxe Levels

The Pickaxe Levels module adds an XP-based levelling system to each player's pickaxe. Levelling up renames the pickaxe, unlocks higher-tier enchants (via the `required-pickaxe-level` gate in each enchant's JSON), and executes optional reward commands.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| XP source | Blocks mined |
| Visual feedback | Vanilla XP bar shows progress toward next level |
| Enchant gate | Enchants can require a minimum pickaxe level |
| Reward commands | Execute commands on each level-up |

---

## Level Progression

Blocks required per level are configured individually in `pickaxe-levels.yml`. Example:

| Level | Display Name | Blocks Required (total) |
|-------|-------------|------------------------|
| I | Level I Pickaxe | 0 |
| II | Level II Pickaxe | 1,000 |
| III | Level III Pickaxe | 5,000 |
| … | … | … |

Each level's `blocks-required` is the cumulative total from level 1 onward.

---

## Commands

Pickaxe levels progress automatically as the player mines — there are no player commands. Admins can set a level directly:

| Command | Description |
|---|---|
| `/pickaxelevel set <player> <level>` | Sets the level on the player's pickaxe (alias `/pxlevel`). The pickaxe's progress is aligned to the assigned level so the level bar reads correctly. The player must be online and holding/carrying a supported pickaxe. |

---

## Permissions

No special permissions required for players — pickaxe levels progress automatically.

| Permission | Description |
|---|---|
| `xprison.pickaxelevels.admin` | Allows use of `/pickaxelevel set`. |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_pickaxe_level%` | Current pickaxe level display name |
| `%xprison_pickaxe_progress%` | Progress bar toward the next level |

---

## Configuration Tips

**Defining levels** — each entry in `pickaxe-levels.yml` needs a `display-name`, `blocks-required` threshold, and an optional `commands` list:

```yaml
levels:
  1:
    display-name: "<yellow>Level I Pickaxe"
    blocks-required: 0
    commands: []
  2:
    display-name: "<gold>Level II Pickaxe"
    blocks-required: 1000
    commands:
      - "xprison tokens give %player% 500"
```

**XP bar** — set `show-progress-on-exp-bar: true` to use the vanilla XP bar as a visual indicator. This overrides normal XP display.

**Linking to enchants** — in any enchant's JSON file, set `"required-pickaxe-level": 3` to prevent players from purchasing that enchant until they reach level 3.

---

## Related Pages

- [pickaxe-levels.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/pickaxe-levels.yml)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Pickaxe Skins](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Skins)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
