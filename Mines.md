# Mines

The Mines module lets you create fully customisable prison mines — any shape, any block composition, with timed or percentage-triggered resets. Each mine integrates with WorldGuard for region protection and optionally displays floating holograms showing live stats.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | File (mine data) + WorldGuard regions |
| Region tool | Wooden axe (point selection) |
| Reset triggers | Timed interval and/or block-percentage threshold |
| Holograms | Blocks left, blocks mined, timed-reset countdown |
| WG integration | Auto-creates region on mine creation |

---

## Commands

All mine commands are under `/mines` (alias `/mine`):

```
/mines create <name>             Create a new mine (select region with wooden axe first)
/mines delete <name>             Delete a mine permanently
/mines redefine <name>           Redefine the mine's region with a new selection
/mines panel <name>              Open the mine management GUI
/mines teleport <name>           Teleport to a mine's warp point
/mines settp <name>              Set a mine's teleport point to your location
/mines tool                      Get the wooden axe selection tool
/mines addblock <name>           Add a block type to the mine composition
/mines reset <name>              Force a manual reset of a mine
/mines rename <name> <new_name>  Rename a mine
/mines list                      List all mines
/mines info <name>               Show composition, volume, reset timer and who is inside
/mines clone <source> <new_name> Copy a mine's blocks and settings into your current selection
/mines save <name>               Force-save mine data to disk
/mines help                      Show the help menu
```

---

## Inspecting and copying mines

**`/mines info <name>`** answers the questions the panel does not: how big the mine is, how much of
it is left, when it resets next, who is standing in it, and exactly what it is made of. Block types
are listed highest percentage first, and if the percentages do not add up to 100% it says so — the
remainder resets to air, which is almost never what you meant.

**`/mines clone <source> <new_name>`** builds a new mine from your current selection and copies the
source mine's block composition, reset type, reset percentage, reset interval, broadcast setting and
potion effects into it. Select the new region with the wand first, exactly as you would for
`/mines create`. On a progression of twenty mines this turns twenty rounds of clicking percentages
into twenty commands.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.mines.admin` | All mine creation and management commands |
| `xprison.mines.list` | View the mine list (`/mines list`) |
| `xprison.mines.tp.<mine_name>` | Teleport to a specific mine |

---

## Mine display names

Messages use `%mine%` for the mine id (`hq_greek`). To show a nicer name, list it under
`mine-names:` in [mines.yml](mines.yml) and use `%mine_name%`:

```yaml
mine-names:
  hq_greek: "<gold>Greek HQ"

messages:
  mine_teleport: "<gradient:#FFD700:#FFAA00>You have been teleported to mine <yellow>%mine_name%!</gradient>"
```

`%mine_name%` works in `mine_teleport`, `mine_no_teleport_location`, `mine_resetting`, `mine_reset`
and the hologram lines. Mines not listed show their id. Names follow the player's language when a
language pack overrides them.

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_mine_<name>_blocks_left%` | Blocks remaining before reset |
| `%xprison_mine_<name>_blocks_left_percentage%` | Remaining blocks as a percentage |
| `%xprison_mine_<name>_reset_time%` | Seconds until the next timed reset |

Replace `<name>` with the internal mine name (case-sensitive).

---

## Configuration Tips

**Creating a mine**
1. Select the two corners of your mine with `/mines tool` (wooden axe).
2. Run `/mines create <name>`.
3. The plugin auto-creates a WorldGuard region with `block-break: ALLOW`.
4. Open `/mines panel <name>` to set block composition, reset settings, and holograms.

**Block composition** — percentages must add up to 100. Blocks are randomly distributed on each reset.

**Reset triggers** — you can use a timed interval (e.g. every 15 minutes), a percentage threshold (e.g. reset when 20% of blocks remain), or both at once.

**Holograms** — mine holograms (timer countdown, blocks left, blocks mined) are powered by the free **[DecentHolograms](https://www.spigotmc.org/resources/96927/)** plugin. Install it, then create/position holograms from the mine panel. DecentHolograms is an optional (soft) dependency: if it isn't installed X-Prison runs normally, the holograms simply won't be displayed. Holograms are rebuilt automatically on every restart, so the timer countdown keeps updating reliably.

**WorldGuard flags** — on creation, the plugin sets `block-break: ALLOW`, `upc-enchants: ALLOW` and `mine-bombs: ALLOW` inside the region so enchant and bomb mechanics work correctly.

---

## Related Pages

- [mines.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/mines.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
