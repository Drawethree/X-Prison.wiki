# Pickaxe Levels

The Pickaxe Levels module adds an XP-based levelling system to each player's pickaxe. Pickaxes gain **experience** as they mine (by default 1 broken block = 1 XP). Levelling up renames the pickaxe, unlocks higher-tier enchants (via the `required-pickaxe-level` gate in each enchant's JSON), and executes optional reward commands.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | On the pickaxe item itself (NBT) |
| XP source | Mining — manual breaks, area enchants and AutoMiner, each with a configurable multiplier |
| Per-block XP | Specific blocks (vanilla or custom) can grant more XP than others |
| Level curve | Explicit per-level list, or generated from a formula |
| Visual feedback | Vanilla XP bar shows progress toward next level; on-screen title on level-up |
| Enchant gate | Enchants can require a minimum pickaxe level |
| Reward commands | Execute commands on each level-up |

---

## How XP Works

Every broken block grants the pickaxe experience:

1. **Base value** — 1 XP by default, or the block's value from `exp-per-block`.
2. **Source multiplier** — the gain is scaled by the `exp-sources` multiplier for how it was mined (`manual`, `area-enchants`, `autominer`, or `api` for addon-granted XP).
3. **Addon hook** — the final amount is fired through `PlayerPickaxeExpGainEvent`, which addons can modify or cancel.

The blocks-broken counter is still tracked on the pickaxe as a pure statistic (`%Blocks%` lore placeholder), but levels are driven by XP.

```yaml
# Multiplier applied to pickaxe exp per gain source (1 block = 1 exp before multipliers)
exp-sources:
  manual: 1.0
  area-enchants: 1.0
  autominer: 0.5      # AFK automining levels pickaxes at half rate
  api: 1.0
# Exp awarded per broken block type. Supports vanilla materials and custom-block ids
# (ItemsAdder 'namespace:id', Nexo 'nexo:id', Oraxen 'oraxen:id'). Unlisted blocks use 'default'.
exp-per-block:
  default: 1
  ANCIENT_DEBRIS: 10
  'nexo:mythril_ore': 25
```

> **Note:** area enchants additionally award the origin block's manual XP — this matches how the blocks-broken statistic has always counted it.

---

## Level Progression

XP required per level is configured individually in `pickaxe-levels.yml`. Example:

| Level | Display Name | XP Required (total) |
|-------|-------------|---------------------|
| I | Level I Pickaxe | 0 |
| II | Level II Pickaxe | 1,000 |
| III | Level III Pickaxe | 5,000 |
| … | … | … |

Each level's `exp_required` is the cumulative total from level 1 onward. The legacy key `blocks_required` is still accepted and means the same thing.

```yaml
levels:
  '1':
    display_name: '<gray>Level I Pickaxe'
    exp_required: 0
  '2':
    display_name: '<green>Level II Pickaxe'
    exp_required: 1000
    rewards:
      - tokens give %player% 10000000
```

### Formula-generated level curves

Instead of listing every level by hand, you can generate the whole curve from a formula (variable: `level`). Explicit entries in `levels` then act as **overrides** for specific levels — perfect for milestone rewards:

```yaml
levels-formula:
  formula: '1000 * (level - 1)^1.5'
  max-level: 100
  display-name: '<gray>Level %level% Pickaxe'
levels:
  '50':
    display_name: '<gold>Halfway There Pickaxe'
    rewards:
      - gems give %player% 1000
```

The formula must be non-decreasing; if it isn't (or fails to evaluate), the plugin logs a warning and falls back to the explicit `levels` list.

---

## Migration from older versions

Nothing to do — the update is fully backwards compatible:

- Old configs using `blocks_required` keep working unchanged.
- Existing pickaxes are migrated automatically: the first time a pre-update pickaxe is held, its XP is seeded from its blocks-broken count. With the default 1:1 rate every player keeps exactly the same level and progress.
- Levels are never taken away — level-ups only move upward.

---

## Commands

Pickaxe levels progress automatically as the player mines — there are no player commands. Admins can set a level directly:

| Command | Description |
|---|---|
| `/pickaxelevel set <player> <level>` | Sets the level on the player's pickaxe (alias `/pxlevel`). The pickaxe's XP is aligned to the assigned level so the progress bar reads correctly. The player must be online and holding/carrying a supported pickaxe. |

---

## Permissions

No special permissions required for players — pickaxe levels progress automatically.

| Permission | Description |
|---|---|
| `xprison.pickaxelevels.admin` | Allows use of `/pickaxelevel set`. |

---

## Next enchant unlock teaser

Whenever a pickaxe levels up, X-Prison follows the level-up message with a second line naming the
next enchant the player will unlock, the currency it is bought with, and how many levels are left:

```
PICKAXE » Your pickaxe just leveled up to Level 1666
> You will unlock Solar Flare (Gems) in 134 levels!
```

The teaser picks whichever **enabled**, level-gated enchant has the lowest `pickaxeLevelRequired`
above the player's new level — addon enchants included. Ties are broken by the lower enchant id.
Once nothing is left to unlock the line is simply omitted.

Configure it under `messages` in `pickaxe-levels.yml`:

```yaml
messages:
  pickaxe-next-unlock: '<dark_gray>> <white>You will unlock %enchant% <dark_gray>(<aqua>%currency%<dark_gray>) <white>in <yellow>%levels% <white>levels!'
```

| Placeholder | Returns |
|-------------|---------|
| `%enchant%` | The enchant's display name, with its own colours |
| `%currency%` | Display name of the currency the enchant is bought with |
| `%levels%` | How many more pickaxe levels are needed |
| `%required_level%` | The pickaxe level the enchant unlocks at |

Set `pickaxe-next-unlock: ''` to disable the extra line.

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_pickaxe_level%` | Current pickaxe level display name |
| `%xprison_pickaxe_progress%` | Progress bar toward the next level |
| `%xprison_pickaxe_exp%` | Current pickaxe XP |
| `%xprison_pickaxe_exp_required%` | XP required for the next level (`∞` at max level) |

### Pickaxe lore placeholders

| Placeholder | Returns |
|-------------|---------|
| `%Blocks%` | Blocks broken with this pickaxe (statistic) |
| `%Exp%` | Current pickaxe XP |
| `%Exp_Required%` | XP threshold of the next level (`∞` at max) |
| `%Blocks_Required%` | Legacy alias of `%Exp_Required%` |

---

## Developer API

- `PlayerPickaxeExpGainEvent` — cancellable, fired on every XP gain; carries the player, pickaxe, `PickaxeExpSource` and a mutable amount.
- `PickaxeExpSource` — extensible source registry (`MANUAL`, `AREA_ENCHANTS`, `AUTOMINER`, `API`; addons can register their own via `PickaxeExpSource.of("MY_SOURCE")`, with a matching `exp-sources` config key).
- `XPrisonPickaxeLevelsAPI` — `getPickaxeExp(pickaxe)`, `addPickaxeExp(player, pickaxe, amount)` (fires the event with source `API`), `setPickaxeExp(player, pickaxe, exp)` (admin-style absolute set).

---

## Configuration Tips

**XP bar** — set `show-pickaxe-level-progress-on-exp-bar: true` to use the vanilla XP bar as a visual indicator. This overrides normal XP display.

**Level-up sound** — `level-up.sound` plays a sound to the player each time the pickaxe gains a level. Off by default. It fires **once per level-up event**, not once per level: a large exp burst can carry the pickaxe up several levels at once, and repeating the same sound within one tick clips into noise instead of reading as several level-ups. `sound` must be a valid `org.bukkit.Sound` constant — a misspelled one is silent, with no error — and Bukkit clamps `pitch` to 0.5–2.0.

**Level-up title** — **Since 2026.3.11.0.** `level-up.title` shows the player a title and subtitle when the pickaxe gains a level. On by default; set `enabled: false` to turn it off. Like the sound and the chat message, it shows **once per level-up event**, using the level actually reached. Supports MiniMessage, PlaceholderAPI, `%level%` (the new level) and `%previous_level%` (the level before). `fade-in`, `stay` and `fade-out` are in seconds.

```yaml
level-up:
  title:
    enabled: true
    title: '<gradient:#FFD700:#FF4500><bold>PICKAXE LEVEL UP</bold></gradient>'
    subtitle: '<gray>Level <white>%previous_level% <dark_gray>» <yellow>%level%'
    fade-in: 1
    stay: 3
    fade-out: 1
```

**Linking to enchants** — in any enchant's JSON file, set `"pickaxeLevelRequired": 3` to prevent players from purchasing that enchant until they reach level 3.

**Tuning AFK progression** — lower `exp-sources.autominer` (e.g. `0.25`) if you don't want AFK automining to level pickaxes at full speed.

---

## Related Pages

- [pickaxe-levels.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/pickaxe-levels.yml)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Pickaxe Skins](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Skins)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
