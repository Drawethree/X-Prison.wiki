# Enchants

The Enchants module is the pickaxe upgrade system at the heart of X-Prison. Players spend tokens (or other currencies) in the enchant menu to level up 20+ custom enchantments, each granting passive bonuses or active effects when mining. Enchants support prestige (a per-enchant progression reset that multiplies the enchant's effectiveness).

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | JSON files (configs) + Database (player data) |
| Enchant count | 20+ built-in; unlimited custom enchants via JSON |
| Prestige per enchant | Yes — reset an enchant to level 0 for a permanent multiplier bonus |
| Pickaxe level gate | Each enchant can require a minimum pickaxe level |
| World restriction | Specific worlds can have enchants disabled |
| Keep on death | Configurable (default: true) |

---

## Commands

```
/enchantmenu                          Open the enchant upgrade GUI
/disenchant                           Open the disenchant (sell back) GUI
/value                                Check the total value of your pickaxe's enchants
/createpickaxe <player> <JSON>        Admin: create a pickaxe from a JSON definition
/givefirstjoinpickaxe <player>        Admin: give a player their first-join pickaxe
```

**Aliases:** `/enchantmenu` → `/enchmenu`; `/disenchant` → `/de`, `/dise`, `/disenchantmenu`

You can also open the enchant menu by right-clicking air or a block while holding a pickaxe (configurable via `open-menu-actions` in `enchants.yml`).

---

## Upgrading & the Enchant Upgrade Menu

Clicking an enchant in the main enchant menu opens that enchant's own **upgrade screen** (the `enchant_upgrade_menu` section of `enchants.yml`). From there players can:

- **Buy levels in bulk** — dedicated buttons for **+1, +5, +25, +50** and **MAX** (as many levels as they can afford). Each button shows the exact number of levels and the total price before purchasing.
- **Toggle the enchant on or off, personally** — an **ENABLED / DISABLED** button lets each player switch an enchant off for themselves. A disabled enchant simply won't trigger while mining, and the choice is stored on the pickaxe (so it survives relogs and doesn't affect other players).
- **Prestige** — for prestige-enabled enchants, the Prestige button appears here too.

Everything on this screen — the title, size, info icon, each upgrade button (which you can add, remove or re-price), the toggle look, and the prestige/back buttons — is configurable. The upgrade amounts are **not hard-coded**: change the `amount` of any button (an integer, or `max`) to offer whatever tiers you like.

---

## Enchant Categories

### Passive — always active
| Enchant | Effect |
|---------|--------|
| Efficiency | Increases mining speed |
| Fortune | Extra blocks broken per swing |
| Unbreaking | Reduces durability loss |
| Haste | Applies Haste potion effect |
| Speed | Applies Speed potion effect |
| Jump Boost | Applies Jump Boost potion effect |
| Night Vision | Applies Night Vision potion effect |
| AutoSell | Auto-sells blocks (replaces toggle) |
| Fly | Applies Fly when mining |

### Currency Rewards — chance-based drops
| Enchant | Effect |
|---------|--------|
| Token Finder | Chance to drop tokens per block |
| Gem Finder | Chance to drop gems per block |
| Salary | Chance to drop money per block |
| Charity | Splits currency reward with online players |
| Blessing | Token reward broadcast to nearby players |
| Gang Value Finder | Contributes value to player's gang |
| Prestige Finder | Drops currency scaled to prestige level |

### Key & Item Rewards
| Enchant | Effect |
|---------|--------|
| Key Finder | Chance to drop crate keys |
| Key-Alls | Chance to give a key to all online players |
| Voucher Finder | Chance to drop command vouchers |
| Robot Finder | Chance to drop autominer time items |
| Pet Finder | Chance to drop pet eggs (requires the Pets addon) |

### Area of Effect
| Enchant | Effect |
|---------|--------|
| Explosive | Breaks blocks in a radius |
| Nuke | Clears the entire mine. **Off by default (`removeBlocks: false`) for performance** — set `removeBlocks: true` in `nuke.json` to enable the full mine-clear (TPS-heavy on large mines). |
| Layer / Jackhammer | Breaks an entire horizontal layer |
| Laser Beam | Breaks a straight line of blocks |

### Multiplier Enchants
| Enchant | Effect |
|---------|--------|
| Token Merchant | Multiplies token rewards |
| Gem Merchant | Multiplies gem rewards |
| Block Booster | Temporarily doubles blocks-broken stat |

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.enchants.admin` | Admin enchant commands |
| `xprison.enchantmenu` | Open the enchant menu |
| `xprison.disenchant` | Open the disenchant menu |
| `xprison.value` | Use the `/value` command |
| `xprison.value.cooldown.bypass` | Bypass the value command cooldown |
| `xprison.enchants.use.<enchant_name>` | Use a specific enchant (all granted by default) |
| `xprison.pickaxe.unbreakable` | Keep pickaxe unbreakable regardless of Unbreaking level |
| `xprison.enchants.bypass.worlds` | Use enchants in worlds where they are disabled |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_pickaxe_level%` | Current pickaxe level |
| `%xprison_pickaxe_progress%` | Progress bar toward next pickaxe level |

---

## Configuration Tips

**Creating custom enchants** — copy `custom-enchant.json` or `custom-currency-enchant.json` from the enchants folder, rename it, and reload. See [Creating Custom Enchants](https://github.com/Drawethree/X-Prison/wiki/Creating-Custom-Enchants).

**Enchant prestige** — when a player prestiges an enchant it resets to level 1 and permanently gains a multiplier (e.g. `+5%` per prestige). Configure `prestige.multiplier` in each enchant's JSON file. Requires the player to have enough server prestiges (`min-server-prestige`).

**Max level** — set `max-level` in the enchant JSON. Set to `-1` for unlimited levels.

**Pickaxe level gate** — set `required-pickaxe-level` in the enchant JSON so players cannot purchase the enchant until their pickaxe reaches that level.

**Choose pickaxe slot** — the enchant menu includes a **Pickaxe Slot** button (`enchant_menu.pickaxe_slot_item`) that opens a *Choose Pickaxe Slot* screen. Players pick which of the 9 hotbar slots their pickaxe lives in; the choice is saved on the pickaxe itself and the pickaxe is automatically moved back to that slot on join, respawn, and pickup so it never drifts around the hotbar. The whole screen — title, size, slot layout, and the selected / available / back / pickaxe-preview items — is configurable under the `pickaxe_slot_menu` section of `enchants.yml`.

---

## Related Pages

- [enchants.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/enchants.yml)
- [Creating Custom Enchants](https://github.com/Drawethree/X-Prison/wiki/Creating-Custom-Enchants)
- [Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
