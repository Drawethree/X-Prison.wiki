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

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.pickaxeskins` | Open the skins GUI |
| `pickaxeskins.skin.<skin_name>` | Access a specific skin in the GUI |

---

## Configuration Tips

**Defining skins** — each skin entry in `pickaxe-skins.yml` needs a name, display info, and an optional `multipliers` block:

```yaml
skins:
  plasma_surge:
    display-name: "<gradient:#00BFFF:#7B68EE>Plasma Surge</gradient>"
    permission: "pickaxeskins.skin.plasma_surge"
    custom-model-data: 110
    multipliers:
      money: 1.8
      tokens: 2.2
      gems: 1.5
    lore:
      - "<gray>Money: <white>1.8x"
      - "<gray>Tokens: <white>2.2x"
      - "<gray>Gems: <white>1.5x"
```

**Custom model data** — set `custom-model-data` to the model ID defined in your resource pack. Set to `0` for no custom texture.

**Multiplier stacking** — skin multipliers stack multiplicatively with the Multipliers module (rank, global, player). A skin with `tokens: 2.2` on top of a 1.5× token global multiplier results in `2.2 × 1.5 = 3.3×` effective tokens.

**GUI layout** — configure `gui-rows`, item slots, and filler material in `pickaxe-skins.yml`. The default layout uses slots `[12,13,14,21,22,23]` in a 4-row GUI.

---

## Related Pages

- [pickaxe-skins.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/pickaxe-skins.yml)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
