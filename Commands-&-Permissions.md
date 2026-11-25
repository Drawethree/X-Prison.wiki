# Commands & Permissions

**Argument notation:** `<required>` `[optional]`

---

## Opening Menus for Other Players (NPC support)

*Since 2026.3.2.0.*

Every X-Prison menu can be opened **on another player's screen**. The menu uses that player's own
data and stays fully interactive for them — this is what lets you put menus behind an NPC.

Commands that take no arguments accept the player name directly:

| Command | Menu |
|---------|------|
| `/rankgui <player>` | Ranks |
| `/prestigegui <player>` | Prestiges |
| `/rebirthgui <player>` | Rebirths |
| `/daily <player>` | Daily Rewards |
| `/autominer <player>` | Auto Miner |
| `/enchantmenu <player>` | Enchants (uses the target's pickaxe) |
| `/disenchant <player>` | Disenchant (uses the target's pickaxe) |
| `/skins <player>` | Pickaxe Skins (uses the target's pickaxe) |

Commands that already have sub-commands use the `open` keyword instead:

| Command | Menu |
|---------|------|
| `/battlepass open <player>` | Battle Pass |
| `/quests open <player>` | Quests |
| `/gang open <player>` | Gang panel |
| `/pickaxequality open <player>` | Pickaxe Quality |
| `/mines list <player>` | Mine list |
| `/blackmarket open <player>` | [Black Market](https://github.com/Drawethree/X-Prison/wiki/Black-Market) (add-on 1.1.0+) |

| Permission | Description |
|-----------|-------------|
| `xprison.menu.other` | Required to open a menu for somebody else. **The console always has it**, so NPCs work with no permission setup. Grant it to a staff rank to let your team do the same in-game. |

### Setting up an NPC

Point the NPC at a **console** command and pass the clicking player's name. With Citizens:

```
/npc command add --type right blackmarket open <player>
```

Most NPC plugins substitute the clicker's name into `<player>` or `%player%` — check your plugin's
own placeholder. The player must be online, which they always are when they click an NPC.

### Configuration

The `menus:` section of `config.yml` holds the switch and all four messages:

```yaml
menus:
  open-for-others: true
  messages:
    players_only: '...'        # console ran a menu command without naming a player
    no_permission: '...'       # sender may not open menus for others
    player_not_online: '...'   # %player%
    opened_for: '...'          # %player%, %menu% - never sent to console
```

Set `open-for-others: false` to disable the feature entirely.

**Notes**

- Permissions are checked against the player who *sees* the menu, so opening `/daily` for someone
  without `xprison.dailyrewards.use` is refused.
- Only online players can be targeted — a menu needs a live player to open on.
- The confirmation message is only sent to player senders, so NPC clicks do not spam your console.

---

## Plugin Administration

| Command | Permission | Description |
|---------|-----------|-------------|
| `/xprison reload [module\|addon\|all]` | `xprison.admin` | Reload the plugin, or a specific module or addon. `all` (default) reloads every module and then every enabled addon |
| `/xprison help` | `xprison.admin` | Open the admin help GUI |
| `/xprison store` | `xprison.admin` | Browse every X-Prison plugin, addon, enchant, dashboard, setup and bundle with prices, descriptions and clickable purchase links. Anything installed on the server is badged **PURCHASED &middot; INSTALLED**. Aliases: `addons`, `shop`, `buy` |
| `/xprison setup` | `xprison.admin` | Open the in-game setup wizard (database, modules) |
| `/xprison health-check` | `xprison.admin` | Print a colour-coded config health report, including any config warnings raised at startup. Aliases: `healthcheck`, `health`, `diagnostics` |
| `/xprison logs` | `xprison.admin` | Show where X-Prison's [log file](https://github.com/Drawethree/X-Prison/wiki/Logging) is and how large it is. Alias: `log` |
| `/xprison logs dump` | `xprison.admin` | Package the logs and a credentials-redacted `config.yml` into a zip for a bug report |
| `/xprison lint` | `xprison.admin` | Check your configuration for problems before your players find them. Aliases: `check-config`, `checkconfig` |
| `/xprison player <name>` | `xprison.admin` | One card of everything X-Prison knows about a player. Works offline. Aliases: `playerinfo`, `lookup` |
| `/xprison perms [group] [player] [page]` | `xprison.admin` | List every permission node with what it gates, 12 per page. Arguments go in any order: a group name (`enchants`, `ranks`, `all`, ... - tab-completed) narrows it to one module, a player name marks which nodes they hold, a number picks the page. Alias: `permissions` |
| `/xprison sim <ranks\|prestige> <income per hour>` | `xprison.admin` | Estimate the hours to each rank or prestige. Alias: `simulate` |
| `/xprison dashboard` | `xprison.admin` | Print the URL of the [Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard) addon (clickable on Paper). Alias: `dash` |
| `/xprison broadcast <message>` | `xprison.admin` | Send a MiniMessage-formatted announcement to every online player. Use this instead of the server's `/broadcast` in reward command lists — EssentialsX escapes MiniMessage tags, so gradients would print as raw text. Alias: `bc` |

The main command also accepts `/prison` by default. Aliases are configurable via `main-command-aliases` in `config.yml`.

---

## Currencies

Each currency registers its own command using the currency's name (e.g. `/tokens`, `/gems`).

| Command | Permission | Description |
|---------|-----------|-------------|
| `/<currency>` | — | Show your own balance |
| `/<currency> balance [player]` | `xprison.currency.command.balance` or `xprison.currency.admin` | Show your balance or another player's (works for offline players) |
| `/<currency> give <player\|@online\|@all> <amount> [-s]` | `xprison.currency.command.give` or `xprison.currency.admin` | Give currency to one player, everyone online, or every player who has ever joined. `@all` asks for a typed confirmation first. Add `-s` to give it **silently**, without telling the receiving player — use it when a reward command already announces itself, so the player does not get two messages |
| `/<currency> remove <player> <amount>` | `xprison.currency.command.remove` or `xprison.currency.admin` | Remove currency from a player |
| `/<currency> set <player> <amount>` | `xprison.currency.command.set` or `xprison.currency.admin` | Set a player's exact balance |
| `/<currency> pay <player> <amount>` | `xprison.currency.command.pay` | Send currency to another player |
| `/<currency> withdraw <amount>` | `xprison.currency.command.withdraw` | Convert currency into a physical item |
| `/<currency> top [page]` | `xprison.currency.top` | Show the richest players for that currency |
| `/<currency> help` | — | Show currency command help |

---

## Ranks

| Command | Permission | Description |
|---------|-----------|-------------|
| `/rankup` | — | Purchase the next rank |
| `/maxrankup` | `xprison.ranks.maxrankup` | Purchase the highest rank you can afford |
| `/ranks` | — | Open the Ranks menu (browse all ranks & rank up). Aliases: `/ranksmenu`, `/rankgui` |
| `/setrank <player> <rank_id>` | `xprison.ranks.admin` | Force-set a player's rank |

---

## Prestiges

| Command | Permission | Description |
|---------|-----------|-------------|
| `/prestige` | — | Purchase the next prestige tier |
| `/maxprestige` | `xprison.prestiges.maxprestige` | Purchase the highest prestige you can afford |
| `/prestiges` | — | Open the Prestiges menu (browse prestiges, or a status view in unlimited mode). Aliases: `/prestigemenu`, `/prestigegui` |
| `/prestigetop` | — | View the prestige leaderboard |
| `/prestigeadmin add <player> <amount>` | `xprison.prestiges.admin` | Add prestige levels to a player |
| `/prestigeadmin set <player> <amount>` | `xprison.prestiges.admin` | Set a player's prestige level |
| `/prestigeadmin remove <player> <amount>` | `xprison.prestiges.admin` | Remove prestige levels from a player |

---

## Rebirths

| Command | Permission | Description |
|---------|-----------|-------------|
| `/rebirth` | — | Execute a rebirth (if requirements are met) |
| `/rebirth info` | — | Show your current rebirth level |
| `/rebirths` | — | Open the Rebirths menu (browse all rebirths with requirements & rebirth). Aliases: `/rebirthmenu`, `/rebirthgui` |
| `/rebirth set <player> <level>` | `xprison.rebirth.command.set` or `xprison.rebirth.admin` | Set a player's rebirth level |
| `/rebirth reset <player>` | `xprison.rebirth.command.reset` or `xprison.rebirth.admin` | Reset a player's rebirth to 0 |

---

## Enchants & Pickaxe

| Command | Aliases | Permission | Description |
|---------|---------|-----------|-------------|
| `/enchantmenu` | `/enchmenu` | `xprison.enchantmenu` | Open the enchant GUI for your held pickaxe |
| `/disenchant` | `/dismenu`, `/de` | `xprison.disenchant` | Open the disenchant/refund GUI |
| `/createpickaxe <type>` | `/cpickaxe`, `/createpick` | `xprison.enchants.admin` | Open the admin pickaxe builder for one of the `supported-pickaxes` (e.g. `diamond_pickaxe`, `netherite_pickaxe`) |
| `/givefirstjoinpickaxe [player]` | — | `xprison.enchants.admin` | Give the configured starter pickaxe |
| `/unsoulbind` | `/clearsoulbind` | `xprison.unsoulbind` | Clear the soulbound owner of your held pickaxe so it can be re-bound or traded |

The enchant menu can also be opened by right-clicking with your pickaxe (configurable via `open-enchant-menu-action` in `enchants.yml`). Right-click also respects the `xprison.enchantmenu` permission.

---

## Mines

| Command | Permission | Description |
|---------|-----------|-------------|
| `/mines tool` | `xprison.mines.admin` | Get the region selection wand |
| `/mines create <name>` | `xprison.mines.admin` | Create a mine from your current selection |
| `/mines delete <name>` | `xprison.mines.admin` | Delete a mine |
| `/mines redefine <name>` | `xprison.mines.admin` | Redefine a mine's region boundaries |
| `/mines rename <name> <new_name>` | `xprison.mines.admin` | Rename a mine |
| `/mines panel <name>` | `xprison.mines.admin` | Open the mine configuration GUI |
| `/mines addblock <name>` | `xprison.mines.admin` | Add the held block to a mine's block list |
| `/mines settp <name>` | `xprison.mines.admin` | Set the teleport location for a mine |
| `/mines reset <name>` | `xprison.mines.admin` | Force a manual mine reset |
| `/mines save <name>` | `xprison.mines.admin` | Force-save a mine's configuration |
| `/mines list` | `xprison.mines.list` | List all mines in a GUI (read-only; separate from admin) |
| `/mines info <name>` | `xprison.mines.admin` | Show a mine's composition, volume, reset timer and who is inside |
| `/mines clone <source> <new_name>` | `xprison.mines.admin` | Copy a mine's blocks and settings into your current selection. Alias: `copy` |
| `/mines tp <name>` | `xprison.mines.tp.<name>` | Teleport to a mine |

---

## Gangs

| Command | Permission | Description |
|---------|-----------|-------------|
| `/gang help` | — | Show gang command help |
| `/gang create <name>` | `xprison.gangs.create` | Create a new gang |
| `/gang info [player\|gang]` | — | View gang information |
| `/gang invite <player>` | — (gang owner) | Invite a player to your gang |
| `/gang accept [gang_name]` | — | Accept a gang invitation |
| `/gang leave` | — | Leave your current gang |
| `/gang kick <player>` | — (gang owner) | Kick a player from your gang |
| `/gang disband` | — (gang owner) | Disband your gang |
| `/gang rename <name>` | — (gang owner) | Rename your gang |
| `/gang top` | — | View the gang leaderboard |
| `/gang chat` | `xprison.gangs.chat` | Toggle gang-only chat mode |
| `/gang value add <gang> <amount>` | `xprison.gangs.admin` | Add value to a gang |
| `/gang value remove <gang> <amount>` | `xprison.gangs.admin` | Remove value from a gang |
| `/gang admin join <player> <gang>` | `xprison.gangs.admin` | Force-add a player to a gang. Alias: `add` |
| `/gang admin kick <player>` | `xprison.gangs.admin` | Force-remove a player from whatever gang they are in |
| `/gang admin rename <gang> <new_name>` | `xprison.gangs.admin` | Rename any gang |
| `/gang admin disband <gang>` | `xprison.gangs.admin` | Force-disband a gang |
| `/gang open <player>` | `xprison.menu.other` | Open the gang panel for another player (see the NPC section above) |

---

## Auto-Sell

| Command | Permission | Description |
|---------|-----------|-------------|
| `/autosell` | `xprison.autosell.toggle` | Toggle auto-sell on or off |
| `/sellall` | `xprison.sellall` | Manually sell all inventory contents |
| `/sellprice <price> <mine>` | `xprison.autosell.admin` | Set the sell price for your held item in a mine region |
| `/sellprice editor <region>` | `xprison.autosell.admin` | Open the sell price editor GUI for a region |
| `/sellprice createregion` | `xprison.autosell.admin` | Create a sell region (must be standing in a WG region) |

---

## Auto-Miner

| Command | Permission | Description |
|---------|-----------|-------------|
| `/autominer` | `xprison.autominer.info` | Check your remaining auto-miner time |
| `/adminautominer give <player> <amount> <unit>` | `xprison.autominer.admin` | Give auto-miner time to a player |
| `/adminautominer remove <player> <amount> <unit>` | `xprison.autominer.admin` | Remove auto-miner time from a player |

Time units: `DAYS`, `HOURS`, `MINUTES`, `SECONDS`

---

## Multipliers

| Command | Permission | Description |
|---------|-----------|-------------|
| `/gmulti <currency> <multiplier> <duration> <unit>` | `xprison.multipliers.admin` | Set a global currency multiplier |
| `/gmulti <currency> reset` | `xprison.multipliers.admin` | Reset the global multiplier for a currency |
| `/pmulti <player> <currency> <multiplier> <duration> <unit>` | `xprison.multipliers.admin` | Set a player-specific multiplier |
| `/pmulti <player> <currency> reset` | `xprison.multipliers.admin` | Reset a player's multiplier |

Time units: `DAYS`, `HOURS`, `MINUTES`, `SECONDS`

---

## Blocks

| Command | Permission | Description |
|---------|-----------|-------------|
| `/blocks [player]` | `xprison.blocks.other` (for other players only) | View your or another player's total blocks mined |
| `/blockstop` | — | View the all-time blocks leaderboard |
| `/blocksadmin add <player> <amount>` | `xprison.blocks.admin` | Add blocks to a player's count |
| `/blocksadmin remove <player> <amount>` | `xprison.blocks.admin` | Remove blocks from a player's count |
| `/blocksadmin set <player> <amount>` | `xprison.blocks.admin` | Set a player's block count |

The `/blockstop` command alias is configurable via `blockstop-command-aliases` in `config.yml`.

---

## Bombs

| Command | Permission | Description |
|---------|-----------|-------------|
| `/bombs give <player> <type> <amount>` | `xprison.bombs.admin` | Give a bomb to a player. Works offline: it waits in their [Lost Items](https://github.com/Drawethree/X-Prison/wiki/Lost-Items) |
| `/bombs list` | `xprison.bombs.admin` | List all configured bomb types |

---

## Pickaxe Levels

| Command | Permission | Description |
|---------|-----------|-------------|
| `/pickaxelevel set <player> <level>` | `xprison.pickaxelevels.admin` | Set the level of the pickaxe the player is holding or carrying; XP is aligned to the new level. Alias: `/pxlevel` |

Levels are otherwise earned by mining - there are no player commands.

---

## Pickaxe Skins

| Command | Permission | Description |
|---------|-----------|-------------|
| `/pickaxeskins` | `xprison.pickaxeskins` | Open the pickaxe skins GUI (hold a pickaxe) |

The aliases (`/skins`, `/pickskin`, `/skin` by default) are configurable via `main-command-aliases` in `pickaxe-skins.yml`.

---

## Pickaxe Quality

| Command | Permission | Description |
|---------|-----------|-------------|
| `/pickaxequality` | `xprison.pickaxequality` | Open the Pickaxe Quality menu. Aliases: `/pquality`, `/pq` |
| `/pickaxequality set <player> <tier>` | `xprison.pickaxequality.admin` | Set a player's pickaxe quality tier |

Individual tiers may additionally require their own permission via the `permission` key in `pickaxe-quality.yml`.

---

## History

| Command | Permission | Description |
|---------|-----------|-------------|
| `/history <player>` | `xprison.history` | Open a player's progression history GUI (the name is required, even for your own) |

---

## Battle Pass

| Command | Permission | Description |
|---------|-----------|-------------|
| `/battlepass` | — | Open the Battle Pass menu. Aliases: `/bp`, `/pass` |
| `/bp addxp <player> <amount>` | `xprison.battlepass.admin` | Give Battle Pass XP to a player |
| `/bp setpremium <player> <true\|false>` | `xprison.battlepass.admin` | Grant or revoke premium for a player |
| `/bp newseason <id>` | `xprison.battlepass.admin` | Start a fresh season (archives current progress) |
| `/bp booster global <multiplier> <amount> <unit>` | `xprison.battlepass.admin` | Start a server-wide Battle Pass XP booster (e.g. `2 1 HOURS`) |
| `/bp booster give <player> <multiplier> <amount> <unit>` | `xprison.battlepass.admin` | Give one player a personal XP booster |
| `/bp booster clear <global\|player>` | `xprison.battlepass.admin` | End the global booster, or a player's personal one |

Boosters multiply every XP gain (global × personal, capped by `boosters.max-multiplier` in
`battlepass.yml`). They live in memory and end on restart.

---

## Quests

| Command | Permission | Description |
|---------|-----------|-------------|
| `/quests` | — | Open the quests menu. Alias: `/missions` |
| `/quests reroll [daily\|weekly]` | `xprison.quests.reroll` | Reroll your daily quests. `weekly` is accepted only when `reroll.allow-weekly` is on in `quests.yml` |

---

## Daily Rewards

| Command | Permission | Description |
|---------|-----------|-------------|
| `/daily` | `xprison.dailyrewards.use` | Open the daily rewards menu. Aliases: `/dailyreward`, `/dailyrewards` |

---

## Milestones

| Command | Permission | Description |
|---------|-----------|-------------|
| `/milestones` | `xprison.milestones` | Open the milestones menu. Aliases: `/milestone`, `/ms`, and anything you set under `gui.aliases` |

A track can also carry its own `permission` in `milestones.yml`, which hides that tab from players
who do not have it.

---

## Season Reset

| Command | Permission | Description |
|---------|-----------|-------------|
| `/xprison season list` | `xprison.admin` | What a reset can wipe |
| `/xprison season dryrun [--include=a,b]` | `xprison.admin` | Count records without deleting |
| `/xprison season reset [--include=a,b] confirm` | `xprison.admin` | Run a season reset. See [Season Reset](https://github.com/Drawethree/X-Prison/wiki/Season-Reset) |

---

## Boosters

| Command | Permission | Description |
|---------|-----------|-------------|
| `/boosters` | `xprison.boosters` | Show your running and queued boosters. Alias: `/booster` |
| `/boosters give <player\|@online> <booster> [amount]` | `xprison.boosters.admin` | Give booster items |
| `/boosters activate <player> <booster>` | `xprison.boosters.admin` | Queue a booster directly (works offline) |
| `/boosters clear <player> [target]` | `xprison.boosters.admin` | Remove a player's boosters |
| `/boosters list` | `xprison.boosters.admin` | List every booster id |

---

## Lost Items

| Command | Permission | Description |
|---------|-----------|-------------|
| `/lostitems` | `xprison.lostitems` (everyone) | Claim, filter, sort or delete items that did not fit in your inventory. Alias: `/lostitem` |
| `/lostitems <player>` | `xprison.lostitems.others` | Open, claim and delete another player's Lost Items, also offline |

---

## Leaderboards

| Command | Permission | Description |
|---------|-----------|-------------|
| `/top [board] [player]` | `xprison.leaderboards` | Open the leaderboards menu, or one board. Aliases: `/leaderboards`, `/lb`, and anything set under `commands` in `leaderboards.yml`. Opening for another player needs `xprison.menu.other` |
| `/xprison leaderboard create <id> <board> [lines]` | `xprison.admin` | Place a hologram board above you (needs DecentHolograms) |
| `/xprison leaderboard move <id>` | `xprison.admin` | Move a hologram board to you |
| `/xprison leaderboard delete <id>` | `xprison.admin` | Remove a hologram board |
| `/xprison leaderboard list` | `xprison.admin` | List boards and placed holograms |
| `/xprison leaderboard refresh` | `xprison.admin` | Recalculate every board now |

---

## Player Settings

| Command | Permission | Description |
|---------|-----------|-------------|
| `/toggles` | — | Open one menu holding every personal on/off switch. Alias: `/settings` |
| `/xprison language [code\|default]` | `xprison.language` (default: everyone) | Pick the language you read X-Prison in. Without an argument it opens the language menu. Alias: `/xprison lang`; extra stand-alone aliases via `language-menu.command-aliases`. **Since 2026.3.15.0** - see [Translations](Translations) |
| `/xprison language list` | `xprison.admin` | List the installed languages and the folder for your own translations |
| `/xprison language export <code>` | `xprison.admin` | Write a bundled pack (or, for `en`, every translatable line with your English text) to `lang/exported/<code>/` |

Modules and addons register their own switches into this menu, so anything you install appears
automatically. Aliases are configurable via `toggles-menu.command-aliases` in `config.yml`.

**Since 2026.3.6.2** the menu also holds **Auto Rankup**, **Auto Prestige** and **Auto Rebirth**.
Each one only appears while the matching server-wide setting (`auto-rank-up` in `ranks.yml`,
`auto-prestige` in `prestiges.yml`, `auto-rebirth` in `rebirths.yml`) is on — the server decides
whether the feature exists at all, the player decides whether it applies to them. A player's choice
is stored in the database and survives relogs and restarts; players who have never touched the
toggle follow the `*-default` setting in the same file (`true`, so nothing changes for a server that
already runs these). Deny `xprison.ranks.autorankup`, `xprison.prestiges.autoprestige` or
`xprison.rebirth.autorebirth` to hide a toggle from a group — they are allowed unless explicitly
denied, so you can also sell them as a donor perk by denying them in the default group.

---

## Permissions Reference

### Administration

All of these default to `op`.

| Permission | Description |
|-----------|-------------|
| `xprison.admin` | Full plugin administration |
| `xprison.enchants.admin` | Use `/createpickaxe` and `/givefirstjoinpickaxe` |
| `xprison.mines.admin` | Full mine management (create, delete, panel, etc.) |
| `xprison.gangs.admin` | Admin override for gangs |
| `xprison.currency.admin` | Give/remove/set all currencies |
| `xprison.autominer.admin` | Manage auto-miner time |
| `xprison.blocks.admin` | Admin block count management; also bypasses blocks command cooldown |
| `xprison.rebirth.admin` | Admin rebirth management |
| `xprison.prestiges.admin` | Admin prestige management |
| `xprison.ranks.admin` | Admin rank management |
| `xprison.multipliers.admin` | Set global and player multipliers |
| `xprison.autosell.admin` | Manage sell prices and regions |
| `xprison.bombs.admin` | Give bombs to players |
| `xprison.battlepass.admin` | Manage Battle Pass XP, premium, seasons and boosters |
| `xprison.pickaxelevels.admin` | Use `/pickaxelevel set` |
| `xprison.pickaxequality.admin` | Use `/pickaxequality set` |
| `xprison.history` | Open any player's history with `/history <player>` |
| `xprison.menu.other` | Open a module menu on another player's screen (the console always has it) |

### Player Features

**Since 2026.3.8.5** every node below is registered with Bukkit together with its default, so a
fresh server needs no LuckPerms setup at all: `everyone` nodes work for every player until you deny
them, `op` nodes are operators only until you grant them, and `nobody` nodes are sold perks that are
never granted implicitly. `/xprison perms` prints the same label next to each node. Older builds
declared no defaults, which meant *every* node was operator-only until granted by hand.

| Permission | Default | Description |
|-----------|---------|-------------|
| `xprison.enchantmenu` | `everyone` | Open the enchant GUI (right-click and `/enchantmenu`) |
| `xprison.disenchant` | `everyone` | Open the disenchant/refund GUI (`/disenchant`) |
| `xprison.sellall` | `everyone` | Use `/sellall` to sell inventory |
| `xprison.autominer.info` | `everyone` | Use `/autominer` to check remaining time |
| `xprison.pickaxeskins` | `everyone` | Open the pickaxe skins GUI |
| `xprison.pickaxequality` | `everyone` | Open the Pickaxe Quality menu and buy tiers |
| `xprison.milestones` | `everyone` | Open the milestones menu (`/milestones`) |
| `xprison.leaderboards` | `everyone` | Open the leaderboards menu (`/top`) |
| `xprison.boosters` | `everyone` | Open your boosters menu (`/boosters`) |
| `xprison.enchants.settings` | `everyone` | Open the per-pickaxe [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) menu from the enchant menu |
| `xprison.enchants.toggle` | `everyone` | Use the ENABLED / DISABLED button in an enchant's upgrade menu |
| `xprison.enchants.pickaxeslot` | `everyone` | Use the Pickaxe Slot button to pick the hotbar slot the pickaxe is bound to |
| `xprison.ranks.autorankup` | `everyone` | Show the Auto Rankup switch in `/toggles` |
| `xprison.prestiges.autoprestige` | `everyone` | Show the Auto Prestige switch in `/toggles` |
| `xprison.rebirth.autorebirth` | `everyone` | Show the Auto Rebirth switch in `/toggles` |
| `xprison.pickaxe.unbreakable` | `nobody` | The pickaxe never loses durability, whatever its Unbreaking level |
| `xprison.blocks.other` | `everyone` | Run `/blocks <player>` to view another player's count |
| `xprison.mines.list` | `everyone` | Run `/mines list` to view the mine list (read-only) |
| `xprison.gangs.chat` | `everyone` | Toggle and use gang chat (`/gang chat`) |
| `xprison.dailyrewards.use` | `everyone` | Open the daily rewards menu (`/daily`) |
| `xprison.currency.top` | `everyone` | View a currency's richest-players leaderboard (`/<currency> top`) |
| `xprison.autosell.toggle` | `everyone` | Allow toggling auto-sell on/off |
| `xprison.gangs.create` | `everyone` | Allow creating a gang |
| `xprison.battlepass.premium` | `nobody` | Treats the player as Battle Pass premium (configurable key) |
| `xprison.quests.reroll` | `everyone` | Allow rerolling quests, via `/quests reroll` or the reroll button in the quests menu |
| `xprison.ranks.maxrankup` | `everyone` | Allow `/maxrankup` |
| `xprison.prestiges.maxprestige` | `everyone` | Allow `/maxprestige` |
| `xprison.mines.tp.<name>` | `per mine` | Teleport to a specific mine |
| `xprison.multiplier.<rank>` | `per rank` | Passive rank-based earnings multiplier |
| `xprison.enchants.bypass.worlds` | `op` | Use enchants in worlds listed under `disabled-worlds` in `enchants.yml`. Does **not** bypass `disabled-worlds` in `config.yml`, which switches X-Prison off entirely |
| `xprison.unsoulbind` | `op` | Use `/unsoulbind` (`/clearsoulbind`) to clear a pickaxe's soulbound owner |
| `xprison.soulbind.bypass` | `op` | Bypass all soulbinding & pickaxe inventory-protection restrictions (staff) |

### Enchant Use Permissions (Optional)
| Permission | Description |
|-----------|-------------|
| `xprison.enchants.use.<rawname>` | Gate a specific enchant by permission. When explicitly **denied** (`false`), the enchant silently skips for that player/group. When the node is **not set at all**, the enchant works normally for everyone. Example: denying `xprison.enchants.use.nuke` for the `default` group restricts Nuke to players who have it explicitly granted. Replace `<rawname>` with the enchant's `rawName` value from its JSON file (e.g. `nuke`, `explosive`, `tokenfinder`). |

### Per-Command Currency Permissions
| Permission | Description |
|-----------|-------------|
| `xprison.currency.command.balance` | `/<currency> balance [player]` - look up a balance by name (`/<currency>` alone needs nothing). Default: `everyone` |
| `xprison.currency.command.give` | Give currency. Default: `op` |
| `xprison.currency.command.remove` | Remove currency. Default: `op` |
| `xprison.currency.command.set` | Set currency balance. Default: `op` |
| `xprison.currency.command.pay` | Pay currency to other players. Default: `everyone` |
| `xprison.currency.command.withdraw` | Withdraw currency as physical item. Default: `everyone` |

`xprison.currency.admin` covers every subcommand. `/<currency> top` is open to everyone but can be
taken away by denying `xprison.currency.top`.

### Per-Command Rebirth Permissions
| Permission | Description |
|-----------|-------------|
| `xprison.rebirth.command.set` | `/rebirth set <player> <level>`. Default: `op` |
| `xprison.rebirth.command.reset` | `/rebirth reset <player>`. Default: `op` |

`xprison.rebirth.admin` covers both.

### Admin Menu Visibility
| Permission | Description |
|-----------|-------------|
| `xprison.mainmenu.modules` | View modules in the admin GUI |
| `xprison.mainmenu.debug` | View debug info in the admin GUI |
| `xprison.mainmenu.addons` | View addons in the admin GUI |
| `xprison.mainmenu.history` | View history in the admin GUI |
| `xprison.mainmenu.store` | Open the store catalogue from the admin GUI |
| `xprison.mainmenu.reset` | View database reset option in the admin GUI |
