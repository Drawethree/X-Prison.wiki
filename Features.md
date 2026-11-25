# Features

X-Prison is a fully modular prison plugin for Paper and Spigot servers. Every feature listed below is its own module — any module can be disabled in `config.yml` if you prefer a different plugin for that responsibility.

---

## Pickaxe Enchantment System

The core of X-Prison is a custom pickaxe enchantment system with **25+ built-in enchants** organized into categories: passive (always-on buffs), currency rewards, area-of-effect mining, key/item drops, and multipliers. Players upgrade enchants through an in-game GUI, spending configurable currencies.

- Enchant levels, costs, and chances are fully configurable per enchant via JSON files
- Clicking an enchant opens its **upgrade menu**: buy +1 / +5 / +25 / +50 / MAX levels (the buttons are yours to re-price), toggle the enchant on or off for yourself, and prestige it
- The enchant, disenchant and admin menus are **paginated**, so a currency can have any number of enchants; every menu returns you to the page you left
- Finished enchants **glow**, and players can hide them from the menu altogether
- Enchants can be refunded for a configurable percentage of their cost
- Each enchant tracks activation history for the **Enchant Prestige System**

### Enchant Prestige System

Once an enchant is maxed out and has accumulated enough activations, players can prestige it from the Prestige button in its upgrade menu. Prestiging resets the enchant level to 0 and permanently increases its reward multiplier. Each enchant has independently configurable prestige settings: maximum prestige tier, required activations formula (supports math expressions), and multiplier per tier.

### Enchant Permission Gating

Individual enchants can be restricted to specific LuckPerms groups or players using the `xprison.enchants.use.<rawname>` permission node. When the node is explicitly **denied** for a group, that group's members cannot trigger the enchant (it silently skips). When the node is not set at all, the enchant is unrestricted. This allows servers to gate powerful enchants (e.g. `xprison.enchants.use.nuke`) behind donor ranks or other progression milestones without modifying the enchant configuration files.

### Pickaxe Levels

Pickaxes gain XP as they mine (per-block values and a source multiplier per module) and level up over time, unlocking higher-tier enchants. Level thresholds - hand-written or generated from a formula - and rewards are configured in `pickaxe-levels.yml`. Every level-up names the next enchant the player is mining towards.

### Pickaxe Skins

Players can apply cosmetic skins to their pickaxe that provide passive stat bonuses. Skins are configured in `pickaxe-skins.yml` and managed through a GUI.

### Pickaxe Quality

A permanent, buyable tier stored on the pickaxe itself. Every pickaxe starts at Tier 0 with no bonus; each tier a player buys permanently multiplies what that pickaxe earns while mining — currency, pickaxe experience and Battle Pass XP, each switchable independently. Tiers are generated from a cost/multiplier formula or defined by hand in `pickaxe-quality.yml`, priced in any configured currency, and bought through a config-driven menu reachable from the pickaxe menu or `/pickaxequality`. Quality stacks multiplicatively with Pickaxe Skins and the Multipliers module.

### Pickaxe Settings

A per-pickaxe settings menu, stored on the tool itself: the periodic mining summary, a master mute for enchant proc messages plus a per-enchant notification list, virtual (reward-only) block breaking for area enchants, enchant animations, and hiding maxed enchants from the menu. See [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings).

### Config Auto-Update

When the plugin is updated, new keys in enchant JSON files are automatically merged into existing server configs — your customizations are never overwritten.

---

## Prison Mines

A complete mine management system with GUI setup:

- Create mine regions using a selection tool, then configure everything through the mine panel GUI
- Each mine automatically gets a WorldGuard region
- Configurable reset types: time-based, percentage-based, or manual
- Gradual reset option (mines fill back in progressively)
- Per-mine teleport locations with per-permission access (`xprison.mines.tp.<name>`)
- Block composition is fully configurable with weighted percentages
- PlaceholderAPI placeholders for each mine's block count and reset timer

---

## Ranks, Prestiges & Rebirths

A three-tier progression system:

| Tier | Command | Description |
|------|---------|-------------|
| Ranks | `/rankup`, `/maxrankup` | Progress through prison ranks by spending money |
| Prestiges | `/prestige`, `/maxprestige` | Reset rank progress for a permanent prestige bonus |
| Rebirths | `/rebirth` | Reset prestige progress for a rebirth tier bonus |

Each tier has configurable cost requirements (supports large numbers and decimal values), rewards, and broadcast messages. Leaderboards are available for prestiges. Rank prices can [scale with the player's prestige and rebirth](https://github.com/Drawethree/X-Prison/wiki/Ranks#rank-cost-scaling), unlimited prestige ladders are bought in one batch, and each of Auto Rankup / Auto Prestige / Auto Rebirth can be switched off per player in `/toggles`.

### Milestones

Ladders of one-time rewards across prestige, rebirth, rank, blocks mined, playtime and pickaxe level - and any track an addon registers. `/milestones` shows a tab per track with live progress; each milestone pays out **once**, even after a rebirth resets the value it was measuring. See [Milestones](https://github.com/Drawethree/X-Prison/wiki/Milestones).

### Boosters

Personal, time-limited multipliers for a currency or Battle Pass XP, redeemed from an item and made for your webstore. A second booster queues behind the first instead of replacing it, boosters only count down while the player is online, and they survive restarts. `/boosters activate` works for offline players. See [Boosters](https://github.com/Drawethree/X-Prison/wiki/Boosters).


### Lost Items

Bombs, boosters and pickaxes that do not fit in a player's inventory - or are given while they are offline - are no longer dropped on the ground or lost: they wait in `/lostitems`, where players claim, filter, sort or delete them. Add-ons deliver through the same storage. See [Lost Items](https://github.com/Drawethree/X-Prison/wiki/Lost-Items).
### Leaderboards

`/top` ranks players by every currency, blocks mined, rank, prestige, rebirths and AutoMiner time, and gangs by value - with player heads and your own position. Place self-updating hologram boards with `/xprison leaderboard create` (DecentHolograms) and use `%xprison_lb_<board>_<position>_name%` placeholders anywhere. Add-ons can register their own boards. See [Leaderboards](https://github.com/Drawethree/X-Prison/wiki/Leaderboards).

---

## Engagement & Retention

A connected loop of three modules designed to keep players logging in and grinding day after day. Each is independently toggleable, fully config-driven, and every reward is an unlimited "reward bundle" (any commands, messages, and a sound). Daily Rewards and Quests both feed Battle Pass XP, and the Battle Pass season reset ties the whole loop together.

### Battle Pass

A seasonal progression track with **Free** and **Premium** reward tracks across **unlimited tiers** (`/battlepass`, `/bp`). Players earn Battle Pass XP from quests, daily rewards, prestiges, and rebirths to climb tiers and claim rewards from a paginated menu. The XP curve is generated automatically (`base + (tier − 1) × increment`, with optional per-tier overrides), premium is unlocked by permission or `/bp setpremium` (easy to sell on your store without pay-to-win), and `/bp newseason <id>` starts a fresh season while archiving old progress. Configured in `battlepass.yml`. See the [Battle Pass](https://github.com/Drawethree/X-Prison/wiki/Battle-Pass) page.

### Quests

Turns ordinary gameplay into rewarded goals with **daily**, **weekly**, and always-on **permanent** quests (`/quests`, `/missions`). Define **unlimited** quests across 9 objective types (mine blocks, earn currency, rank up, prestige, rebirth, trigger enchant, use bomb, join gang, automine), each with an optional currency/enchant filter, configurable target, Battle Pass XP, and reward bundle. Daily/weekly quests are weighted random per player and rotate on a configurable timezone & reset schedule; players can reroll dailies with `/quests reroll`. Progress is tracked automatically off the existing event bus — no extra setup. Configured in `quests.yml`. See the [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests) page.

### Daily Rewards

A streak-based login reward system (`/daily`). Players claim one reward per day from an **unlimited** configurable cycle; consecutive claims build a streak that advances through the cycle and unlocks **milestone bonuses** at any streak values you choose, while missing a day resets the streak. The day boundary uses a configurable timezone & reset hour, claims grant Battle Pass XP, and players are prompted on join when a reward is ready. Configured in `dailyrewards.yml`. See the [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards) page.

---

## Currency System

Create any number of custom currencies (tokens, gems, crystals, etc.). Each currency gets its own:

- Balance command (`/<currency> {player}`)
- Admin give/remove/set commands
- Player-to-player pay command
- Physical item withdrawal (configurable)
- A richest-players leaderboard (`/<currency> top`)
- PlaceholderAPI placeholders
- Multiplier support (player and global)
- `BigDecimal` storage, so OP-scale economies (10^24 and beyond) never overflow, with short-format display that follows the currency's own `format`
- Currencies can be **bound** to the player who earned them - no paying, no withdrawing - for anything that gates progression

Default currencies included: **Tokens**, **Gems**, and **Money** (via Vault).

---

## Multipliers

Apply temporary currency multipliers at the player or server level:

- **Global multiplier** — affects all players' earnings for a currency
- **Player multiplier** — affects a single player's earnings for a currency
- **Rank multiplier** — passive bonus granted by permission node (`xprison.multiplier.<rank>`)
- Supports any time unit: days, hours, minutes, seconds

---

## Auto-Sell System

Automatically sells mined blocks as players mine, depositing money directly into their balance. Per-region sell prices are supported via WorldGuard regions — players standing in a mine region use that mine's prices, and any block the region doesn't price falls back to the global price. Can be toggled per player, with `/sellall` to sell everything on demand.

- **Live earnings action bar** — while auto-sell is on, players see a running session total of what they've earned climb on their action bar; it resets once they stop mining for a few seconds (configurable). Works on both Spigot and Paper.
- Full step-by-step pricing setup (and a "why isn't it selling?" checklist) is on the [AutoSell](https://github.com/Drawethree/X-Prison/wiki/AutoSell) page.

## Player Feedback Sounds

X-Prison plays success/error/neutral sounds on command outcomes across every module (rankups, prestiges, purchases, gang actions, admin commands, and more) so players instantly *hear* whether an action worked. All sounds are configurable — or fully disabled — via the `feedback` section of `config.yml`.

---

## Auto-Miner

Grants players time-based automated mining. Admins can give or remove autominer time in any time unit. Supports a configurable autominer region (WorldGuard).

---

## Gangs

A social competition system:

- Players create and join gangs
- Gang value accumulates through gameplay
- Gang leaderboard (`/gang top`)
- Gang chat toggle
- Owner controls: invite, kick, disband, rename
- Admin override commands for force-add, force-remove, force-disband

---

## Mine Bombs

Throwable items that explode a section of a mine. Bomb types and radii are configurable in `bombs.yml`. Admins give bombs via `/bombs give`.

---

## Block Tracking

Tracks total blocks mined per player with leaderboards:

- All-time blocks leaderboard
- Admin add/remove/set commands
- PlaceholderAPI support with multiple format options (raw, comma-separated, abbreviated)

---

## Mining Stats

Tracks detailed per-player mining statistics for analytics and display purposes. Configurable in `mining-stats.yml`.

---

## Player History

An in-game GUI showing a player's progression history: ranks, prestiges, rebirths, and other milestones.

---

## Player Settings

`/toggles` is one menu holding every personal on/off switch - auto-sell, the mining summary, auto rankup / prestige / rebirth and anything an addon registers. Choices are stored in the database and work while the player is offline.

## Per-World Scope

`disabled-worlds` in `config.yml` switches X-Prison off in a world entirely: vanilla pickaxes break and drop normally, nothing procs, counts or sells. Outside those worlds a plain vanilla pickaxe always works; only a real X-Prison pickaxe is held to the `upc-enchants` region flag.

## Administration

`/xprison lint` checks the configuration for problems before players find them, `/xprison health` prints a status report, `/xprison perms` lists every permission node with what it gates, `/xprison player <name>` shows one card of everything X-Prison knows about a player, `/xprison sim` estimates the hours to each rank or prestige, and `/xprison logs` points at the plugin's own [log folder](https://github.com/Drawethree/X-Prison/wiki/Logging). `/xprison store` browses the whole Prison Store in game and marks what the server already runs.

## Nicknames

A lightweight persistence layer that stores a display nickname for each player, used by other modules and addons (such as the [Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard)) to show a human-readable name instead of a raw UUID. It has no player-facing commands of its own — nicknames are set and read through the API.

---

## Soft Integrations

| Plugin | Purpose |
|--------|---------|
| **PlaceholderAPI** | Expose all plugin data to scoreboards, chat, etc. |
| **LuckPerms** | Rank permissions and multiplier permission nodes |
| **Vault** / **ExcellentEconomy** / **PlayerPoints** | Back a currency with an external economy - see the hook pages |
| **ItemsAdder** | Custom blocks in mines & auto-sell, and custom items as menu icons across every module (Ranks, Prestiges, Rebirths, Gangs, AutoMiner, Enchants, Pickaxe Skins) |
| **Nexo** / **Oraxen** | Custom blocks in mines & auto-sell via the `nexo:` / `oraxen:` prefixes |
| **DecentHolograms** | Mine holograms (timer, blocks left, blocks mined) |
| **Multiverse-Core** | Loaded before X-Prison so mines in other worlds resolve on startup |
| **UltraBackpacks** | Replaces the built-in auto-sell system when present |

---

## Developer API

X-Prison exposes a comprehensive public API via the [X-PrisonAPI](https://github.com/Drawethree/X-PrisonAPI) project. Addon developers can:

- Register custom enchantments
- Listen to and cancel plugin events (rank-up, prestige, rebirth, enchant prestige, and more)
- Read player data (blocks, currency, rank, prestige, rebirth)
- Integrate with the enchant prestige system via `PrestigeableEnchant` interface and `XPrisonEnchantPrestigeEvent`

---

## Module Toggle

Every module can be independently enabled or disabled in `config.yml` under the `modules:` section. Disabling a module stops it from loading entirely, so you can use external plugins as replacements for any feature.

```yaml
modules:
  currencies: true
  blocks: true
  ranks: true
  prestiges: true
  rebirths: true
  multipliers: true
  enchants: true
  autosell: true
  autominer: true
  pickaxe_levels: true
  pickaxe_skins: true
  pickaxe_quality: true
  gangs: true
  mines: true
  bombs: true
  history: true
  mining_stats: true
  battlepass: true
  quests: true
  dailyrewards: true
  milestones: true
  boosters: true
  leaderboards: true
```
