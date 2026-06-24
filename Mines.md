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
/mines save <name>               Force-save mine data to disk
/mines migrate <plugin>          Import mines from another plugin
/mines help                      Show the help menu
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.mines.admin` | All mine creation and management commands |
| `xprison.mines.list` | View the mine list (`/mines list`) |
| `xprison.mines.tp.<mine_name>` | Teleport to a specific mine |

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

**WorldGuard flags** — on creation, the plugin sets `block-break: ALLOW` and `upc-enchants: ALLOW` inside the region so enchant mechanics work correctly.

---

## Related Pages

- [mines.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/mines.yml)
- [Migrating Mines](https://github.com/Drawethree/X-Prison/wiki/Migrating-Mines)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
