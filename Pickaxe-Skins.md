# Pickaxe Skins

The Pickaxe Skins module lets players apply cosmetic skins to their pickaxes. Each skin can optionally carry passive boosts — currency multipliers (money, tokens, gems), an enchant proc chance multiplier, a pickaxe XP multiplier and a Battle Pass XP multiplier — making them both cosmetic and progression upgrades. Skins are permission-gated and use custom model data for resource-pack textures.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Cosmetic | Yes — custom model data, plus `item-model` / `tooltip-style` on 1.21.3+ |
| Stat boosts | Optional per-skin currency, enchant proc, pickaxe XP and Battle Pass XP multipliers |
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

## Skin status: locked, unlocked, equipped

**Since 2026.3.10.2** every skin item in the menu carries a status line, the way the enchant menu
shows *Locked / Unlocked Enchant*. The item stays the player's pickaxe with the skin's
`custom-model-data` and full description, so players always see what a skin offers:

```yaml
skins-gui:
  skin-item:
    name: '%skin% %status_tag%'
    lore:
      - '%description%'
      - ' '
      - '%status%'
    status:
      locked: '<red><bold>LOCKED</bold> <gray>You have not unlocked this skin.'
      unlocked: '<green><bold>UNLOCKED</bold> <gray>Click to equip!'
      equipped: '<gold><bold>EQUIPPED</bold> <gray>This skin is active.'
    status-tag:
      locked: '<dark_gray>[<red>Locked<dark_gray>]'
      unlocked: '<dark_gray>[<green>Unlocked<dark_gray>]'
      equipped: '<dark_gray>[<gold>Equipped<dark_gray>]'
```

- The state resolves per viewing player: **locked** = missing the skin's `permission`,
  **unlocked** = has it, **equipped** = applied to the pickaxe the menu was opened with. An
  equipped skin shows *equipped* even if the permission has since expired.
- `%status%` is the full line (`status` block) meant for the lore; `%status_tag%` is the short tag
  (`status-tag` block) meant for the name. Both work anywhere in `name` and `lore` - drop
  `%status_tag%` from `name` if you only want the lore line.
- Other placeholders: `%skin%` (display name), `%skin_id%`. A lore line containing `%description%`
  is replaced by the skin's description lines.
- Clicking a locked skin plays the error sound and sends `messages.no-permission`. A skin entry
  with no `permission` key is unlocked for everyone.

---

## Boosts

**Since 2026.3.10.1** a skin can carry three boosts besides its currency multipliers. Every key is
optional; a missing key or `1.0` means no boost, and `0` or a negative value is treated as no boost
rather than silencing anything.

| Key | What it scales | Applies to |
|---|---|---|
| `multipliers.<currency>` | Currency earned while mining | Payouts with cause `MINING` (own pickaxe only) |
| `enchant-proc-multiplier` | Proc chance of every chance-based enchant on the pickaxe | Block-break enchants (Explosive, Laser, Key Finder, Salary, …) **and** the reward-multiplier enchants rolled on payouts (Token Merchant, Gem Merchant, Second Hand, …). Addon enchants included. The boosted chance is capped at 100%; enchants that always trigger are unaffected. |
| `pickaxe-exp-multiplier` | Pickaxe XP ([Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels)) | Every mining source — manual swings, area enchants, Auto Miner and addon-registered sources. XP granted through the API or `/pickaxelevel` admin commands is never scaled. |
| `battlepass-xp-multiplier` | Battle Pass XP | Mining XP only (`XpSource.MINING`), the same as Pickaxe Quality tiers. |

`enchant-proc-multiplier: 1.1` turns a 5% Key Finder into 5.5%; `2.0` doubles every proc chance.
The enchant menu keeps showing the enchant's base chance.

All boosts stack multiplicatively with [Pickaxe Quality](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Quality)
tiers and the [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers) module.

---

## Default skin for new players

From **2026.3.15.2**, set `skin:` under `first-join-pickaxe` in [enchants.yml](enchants.yml) to a skin
id from `pickaxe-skins.yml`. The starter pickaxe then arrives with that skin equipped (look, name and
boosts), exactly as if the player had picked it in `/skins`. It is applied even if the player lacks
the skin's permission. An unknown id, or the Pickaxe Skins module being disabled, logs a warning and
gives the pickaxe without a skin.

```yaml
first-join-pickaxe:
  enabled: true
  skin: 'plasma'
```

---

## Configuration Tips

**Defining skins** — each skin entry in `pickaxe-skins.yml` needs a name, display info, and any of the optional boosts:

```yaml
skins:
  plasma:
    name: "<gradient:#00ffff:#008b8b><bold>Plasma Surge</bold></gradient>"
    description:
      - "<gold>Money <white>1.8x"
      - "<gold>Tokens <white>2.2x"
      - "<gold>Gems <white>1.5x"
      - " "
      - "<gold>Enchant Procs <white>1.1x"
      - "<gold>Pickaxe XP <white>1.25x"
      - "<gold>Battle Pass XP <white>1.1x"
    custom-model-data: 110
    multipliers:
      money: 1.8
      tokens: 2.2
      gems: 1.5
    enchant-proc-multiplier: 1.1
    pickaxe-exp-multiplier: 1.25
    battlepass-xp-multiplier: 1.1
    permission: "pickaxeskins.skin.plasma"
```

The description is plain lore — there is no placeholder that expands the numbers, so keep the lines in
sync with the values by hand.

**Removing a skin** — delete its block from `skins` and restart. From **2026.3.2.6** onwards a deleted
skin stays deleted; older versions wrote the shipped `plasma` skin back into your file on every
startup. To run with no skins at all, keep the heading and give it an empty value:

```yaml
skins: {}
```

A pickaxe that already has a removed skin applied keeps its look until the player clicks **Reset
Skin** in the menu. The skin's multipliers stop applying as soon as it is gone from the config.

**Custom model data** — set `custom-model-data` to the model ID defined in your resource pack. Set to `0` for no custom texture.

**Item model & tooltip style** — on 1.21.3+ servers a skin can also set `item-model` and `tooltip-style` to namespaced keys from your ItemsAdder / Nexo / Oraxen pack (e.g. `item-model: 'nexo:plasma_pickaxe'`). Switching or resetting the skin removes them again. See [Item Models & Tooltips](Item-Models-and-Tooltips).

**Multiplier stacking** — skin multipliers stack multiplicatively with the Multipliers module (rank, global, player) and Pickaxe Quality. A skin with `tokens: 2.2` on top of a 1.5× token global multiplier results in `2.2 × 1.5 = 3.3×` effective tokens. The same goes for the proc / pickaxe XP / Battle Pass XP boosts against a Quality tier that boosts the same thing.

**GUI layout** — configure `gui-rows`, item slots, and filler material in `pickaxe-skins.yml`. The default layout uses slots `[12,13,14,21,22,23]` in a 4-row GUI.

---

## Related Pages

- [pickaxe-skins.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/pickaxe-skins.yml)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
