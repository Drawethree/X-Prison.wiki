# Pickaxe Skins

The Pickaxe Skins module lets players apply cosmetic skins to their pickaxes. Each skin can optionally carry passive currency multipliers (money, tokens, gems), making them both cosmetic and progression upgrades. Skins are permission-gated and use custom model data for resource-pack textures.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Cosmetic | Yes — custom model data for resource-pack textures |
| Stat boosts | Optional per-skin currency multipliers |
| GUI | 4-row inventory menu |
| Default skin | Players can reset to the default (no skin) |

---

## Commands

```
/skins            Open the pickaxe skins GUI
```

**Aliases:** `/pickskin`, `/skin`

The menu is also reachable from the **Skins** button in the pickaxe menu and in the admin
`/createpickaxe` menu. From **2026.3.4.1** onwards, closing it — or applying or resetting a skin —
reopens the menu it was opened from; opened with `/skins` it simply closes.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.pickaxeskins` | Open the skins GUI |
| `pickaxeskins.skin.<skin_name>` | Access a specific skin in the GUI |

---

## Returning to the pickaxe menu

**Since 2026.3.4.1** the skins menu reopens whichever menu it was opened from when a player closes
it, picks a skin, or resets one — so opening skins from the Pickaxe Menu no longer dumps the player
back into the world.

**Since 2026.3.8.4** there is a visible button for it, at slot **27**:

```yaml
skins-gui:
  items:
    back-item:
      enabled: true
      slot: 27
      name: '<red><bold>Go Back'
      material: ARROW
      custom_model_data: 0
      lore:
        - ' '
        - '<gray>Return to the pickaxe menu.'
```

The button is only drawn when there is somewhere to go back to. Opened from the Pickaxe Menu it
returns there; opened straight from `/skins` the slot stays empty, the same way the
[Pickaxe Quality](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Quality) menu's back button
behaves. Set `enabled: false` to remove it and rely on closing the menu instead.

---

## Configuration Tips

**Defining skins** — each skin entry in `pickaxe-skins.yml` needs a name, display info, and an optional `multipliers` block:

```yaml
skins:
  plasma:
    name: "<gradient:#00ffff:#008b8b><bold>Plasma Surge</bold></gradient>"
    description:
      - "<gold>Money <white>1.8x"
      - "<gold>Tokens <white>2.2x"
      - "<gold>Gems <white>1.5x"
    custom-model-data: 110
    multipliers:
      money: 1.8
      tokens: 2.2
      gems: 1.5
    permission: "pickaxeskins.skin.plasma"
```

**Removing a skin** — delete its block from `skins` and restart. From **2026.3.2.6** onwards a deleted
skin stays deleted; older versions wrote the shipped `plasma` skin back into your file on every
startup. To run with no skins at all, keep the heading and give it an empty value:

```yaml
skins: {}
```

A pickaxe that already has a removed skin applied keeps its look until the player clicks **Reset
Skin** in the menu. The skin's multipliers stop applying as soon as it is gone from the config.

**Custom model data** — set `custom-model-data` to the model ID defined in your resource pack. Set to `0` for no custom texture.

**Multiplier stacking** — skin multipliers stack multiplicatively with the Multipliers module (rank, global, player). A skin with `tokens: 2.2` on top of a 1.5× token global multiplier results in `2.2 × 1.5 = 3.3×` effective tokens.

**GUI layout** — configure `gui-rows`, item slots, and filler material in `pickaxe-skins.yml`. The default layout uses slots `[12,13,14,21,22,23]` in a 4-row GUI.

---

## Related Pages

- [pickaxe-skins.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/pickaxe-skins.yml)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
