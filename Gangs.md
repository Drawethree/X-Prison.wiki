# Gangs

The Gangs module lets players form groups, compete on a value-based leaderboard, and communicate over a private chat channel. Gang value accumulates through the Gang Value Finder enchant and admin commands.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Max members | Configurable (default: 5) |
| Max name length | Configurable (default: 10 characters) |
| Friendly fire | Configurable (default: disabled) |
| Leaderboard | Top gangs by total value |
| Chat | Dedicated gang chat channel |
| Invitations | Expire after 5 minutes |

---

## Commands

All gang commands are under `/gang`:

```
/gang create <name>                     Create a new gang
/gang invite <player>                   Invite a player to your gang
/gang accept <gang_name>                Accept a pending invitation
/gang kick <player>                     Kick a member from your gang
/gang leave                             Leave your gang
/gang disband                           Disband your gang (owner only)
/gang info [player]                     View gang info (your own or another player's)
/gang rename <new_name>                 Rename your gang
/gang chat                              Toggle gang chat on/off
/gang top                               View the gang value leaderboard
/gang value add <gang> <amount>         Admin: add value to a gang
/gang value remove <gang> <amount>      Admin: remove value from a gang
/gang admin join <player> <gang>        Admin: force-join a player to a gang (alias: add)
/gang admin kick <player>               Admin: remove a player from whatever gang they are in
/gang admin disband <gang>              Admin: forcibly disband a gang
/gang admin rename <gang> <new_name>    Admin: rename any gang
/gang open <player>                     Open the gang panel for another player (xprison.menu.other)
/gang help                              Show the help menu
```

Running `/gang` with no arguments opens the **gang panel** GUI. Players who are not in a gang (and the
console) see the help menu instead; staff with the gangs admin permission also get the `gang-admin-help-menu`
from `gangs.yml` below it. The aliases (`/gang`, `/gangs`) are
configurable via `gangs-command-aliases` in `gangs.yml`.

Every argument tab-completes: player names, gang names, or your pending invitations, depending on
the subcommand. Players only see the subcommands they have permission to use.

---

## Gang Menus

All gang GUIs are **fully configurable** under the `gui:` section of [`gangs.yml`](https://github.com/Drawethree/X-Prison/wiki/gangs.yml):

- **Panel** (`gui.panel`) — the main `/gang` panel and its buttons (info, rename, members, invites, disband). Buttons still only appear when the player has the relevant permission.
- **Manage Members** (`gui.members`) — title, filler, member slots and the head item layout/lore. Right-click a head to kick.
- **Pending Invites** (`gui.invites`) — title, filler, invite slots and the head item layout/lore. Right-click a head to cancel.
- **Disband confirmation** (`gui.disband`) — title, info item, and the YES/NO item materials, names and slot lists (shared by the player and admin disband screens).

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.gangs.admin` | All admin gang commands |
| `xprison.gangs.create` | Create a gang (`/gang create`) |
| `xprison.gangs.chat` | Use gang chat (`/gang chat`) |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_gang%` | Player's gang name, or `No Gang` |
| `%xprison_gang_name%` | Alias for above |

---

## Configuration Tips

**Restricted names** — add words to the `restricted-names` list in `gangs.yml` to prevent gangs from using offensive or reserved names.

**Color codes** — set `allow-color-codes: true` to let gang names contain `&` color codes or MiniMessage tags.

**Leaderboard refresh** — gang top updates every `top-update-interval` seconds (default 60). Lower it for more responsive leaderboards on smaller servers.

**Value from enchants** — the Gang Value Finder pickaxe enchant automatically adds value to a player's gang whenever it activates during mining. Configure the enchant in `gangvaluefinder.json`.

**Friendly fire** — set `friendly-fire: true` if you want gang members to be able to damage each other in PvP.

---

## Related Pages

- [gangs.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/gangs.yml)
- [gangvaluefinder.json — Enchant Config](https://github.com/Drawethree/X-Prison/wiki/gangvaluefinder.json)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
