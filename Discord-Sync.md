# Discord Sync Addon

The Discord Sync addon is an optional premium add-on for X-Prison that connects your Minecraft server to a Discord server in real time. It posts event notifications via webhooks, schedules automatic leaderboard posts, lets players link their Minecraft and Discord accounts, syncs in-game chat with a Discord channel, and exposes Discord slash commands for querying server data — all without any external hosting beyond your own Discord bot.

---

## Table of Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Creating a Discord Bot](#creating-a-discord-bot)
4. [Configuration](#configuration)
5. [Event Notifications](#event-notifications)
6. [Embed Customization](#embed-customization)
7. [Chat Sync](#chat-sync)
8. [Bot Presence](#bot-presence)
9. [Account Linking](#account-linking)
10. [Role Sync](#role-sync)
11. [Discord Slash Commands](#discord-slash-commands)
12. [Config Diagnostics](#config-diagnostics)
13. [Votes and Punishments](#votes-and-punishments)
14. [Disabled Worlds](#disabled-worlds)
15. [Leaderboard Scheduler](#leaderboard-scheduler)
16. [Server Health Monitor](#server-health-monitor)
17. [Admin Commands](#admin-commands)
18. [Delivery Queue](#delivery-queue)
19. [Messages](#messages)
20. [Debug Mode](#debug-mode)
21. [Troubleshooting](#troubleshooting)

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | `2026.3.8.3` or newer |
| **Java 17+** | Required |
| **Paper / Spigot / Folia** | 1.13 – latest |
| **Discord Bot Application** | A bot token from the [Discord Developer Portal](https://discord.com/developers/applications) |
| **PlaceholderAPI** | Optional — only needed if you want `%placeholder%` expansion in formats |

---

## Installation

1. Download `X-Prison-Discord-*.jar` from your purchase platform.
2. Place the JAR inside `plugins/X-Prison/addons/`.
3. Restart the server (do not use `/reload`).
4. The addon starts in **setup mode** and prints a step-by-step guide to console — no crash, no bot connection yet. Follow the guide, then continue below.
5. Edit `plugins/X-Prison/addons/Discord/discord.yml` (see [Configuration](#configuration) below).
6. Run `/xpdiscord reload` — the bot connects and all features become active.

> The `/xpdiscord` admin command is always available even in setup mode, so you can reload without restarting.

### Upgrading from an older version

New options added by an addon update take effect immediately using their default value — nothing needs to be added to your file, and your file is **never rewritten**, so your comments, ordering and formatting stay exactly as you left them. The console lists how many new options are running on their defaults; add the ones you want to change to `discord.yml`.

### Upgrading from 1.x to 2.0.0

2.0.0 renames the addon to **Discord** and renames its files. All of it happens by itself on the first boot, before a single setting is read:

| Was | Is now |
|---|---|
| `addons/X-Prison Discord Sync/` | `addons/Discord/` |
| `config.yml` | `discord.yml` |
| `messages.yml` | `discord-messages.yml` |
| `&a` colour codes, `{brace}` placeholders in messages | MiniMessage tags, `%percent%` placeholders |

Your settings, webhooks, role mappings and account links are all kept. Your original message file is copied to `discord-messages.yml.v1.bak` before it is converted — that is the one file the addon rewrites, and Bukkit's YAML writer does not keep comments. A record of what ran is left in `.migrations`.

If anything in the move fails, the addon **refuses to start and deletes nothing**, naming the file it stopped on. Fix it or move the folder by hand, then restart — never let a half-moved folder boot, or you will be reconfiguring from scratch with the old folder still holding your links.

> Chat-sync formats live in your own `discord.yml`, so both `{player}` and `%player%` keep working there. You never have to touch them.

---

## Creating a Discord Bot

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click **New Application**.
2. Go to the **Bot** tab → **Reset Token** → copy the token into `bot.token` in the config.
3. Under **Privileged Gateway Intents**, enable:
   - **Server Members Intent** — always required
   - **Message Content Intent** — only required when `chat-sync.enabled: true`
4. Go to **OAuth2 → URL Generator**, tick `bot` and `applications.commands`, then tick **Send Messages**, **Embed Links**, and **Use Slash Commands** permissions. Open the generated URL to invite the bot to your server.
5. Copy your Discord server's ID (right-click the server icon → **Copy Server ID** — requires Developer Mode in Discord Settings → Advanced) into `bot.guild-id`.

---

## Configuration

The addon generates its config at `plugins/X-Prison/addons/Discord/discord.yml`. Anything you leave out uses the shipped default, so a short file is a valid file.

```yaml
# Enable verbose debug logging — set to true only when troubleshooting
debug: false

bot:
  token: "REPLACE_ME"
  guild-id: "REPLACE_ME"
  # How long to wait for Discord before warning that it has not answered. The bot keeps
  # retrying in the background either way; this only controls the console warning.
  connect-timeout-seconds: 60

commands:
  # In-game player command name (e.g. /discord link). Changes require a server restart.
  player-command: "discord"
  player-command-aliases: []
  # In-game admin command name (e.g. /xpdiscord reload). Changes require a server restart.
  admin-command: "xpdiscord"
  admin-command-aliases: []
  # Discord role ID required to use /prison slash commands. Leave empty to allow everyone.
  required-role-id: ""
  # Per-user cooldown in seconds between /prison command uses. Set to 0 to disable.
  cooldown-seconds: 5

webhooks:
  progression: "REPLACE_ME"
  gangs: "REPLACE_ME"
  mines: "REPLACE_ME"
  multipliers: "REPLACE_ME"
  connections: "REPLACE_ME"
  engagement: "REPLACE_ME"
  votes: "REPLACE_ME"
  # Staff-only. Point this at a channel your players cannot read.
  moderation: "REPLACE_ME"
  # Mega Boss fights and mine boss kills from the X-Prison Bosses addon.
  bosses: "REPLACE_ME"

leaderboard-channel-id: "REPLACE_ME"

primary-currency: "tokens"

events:
  rank-up:
    enabled: true
    webhook: progression
    min-rank-id: 0
    dm-linked-player: true

  prestige:
    enabled: true
    webhook: progression
    dm-linked-player: true

  rebirth:
    enabled: true
    webhook: progression
    dm-linked-player: true

  pickaxe-level-up:
    enabled: true
    webhook: progression

  gang-create:
    enabled: true
    webhook: gangs

  gang-disband:
    enabled: true
    webhook: gangs

  gang-join:
    enabled: false
    webhook: gangs

  gang-leave:
    enabled: false
    webhook: gangs

  mine-reset:
    enabled: false
    webhook: mines

  multiplier-received:
    enabled: true
    webhook: multipliers

  player-join:
    enabled: true
    webhook: connections

  player-leave:
    enabled: true
    webhook: connections

chat-sync:
  enabled: false
  channel-id: "REPLACE_ME"
  # Discord role ID required to have messages relayed to Minecraft. Leave empty to allow everyone.
  required-role-id: ""
  # Placeholders: %player%, %message%. Supports PlaceholderAPI if installed.
  mc-to-discord-format: "[%player%] %message%"
  # MiniMessage format. Placeholders: %username%, %message%.
  discord-to-mc-format: "<aqua>[Discord]</aqua> <white>%username%</white><gray>: %message%</gray>"

leaderboards:
  enabled: true
  schedule: DAILY
  post-time: "18:00"
  top: 10
  boards:
    - RANK
    - PRESTIGE
    - REBIRTH
    - GANGS
  currencies:
    - tokens
  # When true, the scheduler edits the existing leaderboard message instead of posting a new one.
  persistent-messages: true

account-linking:
  enabled: true
  code-expiry-seconds: 300
  # Max /link attempts per Discord user per hour. Set to 0 to disable.
  max-attempts-per-hour: 5

role-sync:
  enabled: false
  rank-roles:
    10: "ROLE_ID_HERE"
    20: "ROLE_ID_HERE"
  prestige-roles:
    1: "ROLE_ID_HERE"
    5: "ROLE_ID_HERE"
  rebirth-roles:
    1: "ROLE_ID_HERE"
  # Role granted to all players who link their account. Removed on unlink if remove-on-unlink is true.
  linked-role-id: ""
  # Remove all milestone roles and linked-role when a player unlinks.
  remove-on-unlink: false

presence:
  enabled: true
  update-interval-seconds: 30
  # PLAYING, WATCHING, LISTENING, COMPETING
  activity-type: WATCHING
  # Placeholders: {online}, {max}. Supports server-level PlaceholderAPI if installed.
  text: "{online} players online"

server-health:
  enabled: false
  # Webhook URL for TPS/memory alerts (create a dedicated admin-only channel webhook).
  webhook: "REPLACE_ME"
  # How often (seconds) to sample TPS and memory. Minimum: 10.
  check-interval-seconds: 30
  tps-alert:
    enabled: true
    threshold: 17.0       # alert when 1-minute TPS drops below this
    cooldown-seconds: 300 # minimum seconds between repeated alerts
  memory-alert:
    enabled: true
    threshold-percent: 85 # alert when JVM heap usage exceeds this %
    cooldown-seconds: 300
```

### Key options

| Option | Description |
|---|---|
| `debug` | Set `true` to enable verbose debug output. Use only when troubleshooting — output is very noisy |
| `bot.token` | Your Discord bot token from the Developer Portal |
| `bot.guild-id` | The numeric ID of your Discord server |
| `bot.connect-timeout-seconds` | How long to wait before the console says Discord has not answered. The bot keeps retrying regardless (default: `60`, minimum `10`) |
| `commands.player-command` | In-game command name for the player linking command (default: `discord`). Restart required to take effect |
| `commands.player-command-aliases` | Additional aliases for the player command (e.g. `[disc, dc]`) |
| `commands.admin-command` | In-game admin command name (default: `xpdiscord`). Restart required to take effect |
| `commands.admin-command-aliases` | Additional aliases for the admin command |
| `commands.required-role-id` | Discord role ID required to use `/prison` slash commands. Leave empty (`""`) to allow all members |
| `commands.cooldown-seconds` | Seconds between `/prison` uses per Discord user. `0` disables the cooldown |
| `webhooks.*` | Webhook URLs created in Discord channel settings. Each key is a name referenced by events |
| `leaderboard-channel-id` | Numeric channel ID where leaderboard embeds are posted |
| `primary-currency` | Currency behind `{balance}` and `{currency_name}` in the rank-up embed |
| `events.<key>.enabled` | Whether this event posts a Discord notification |
| `events.<key>.webhook` | Which webhook key to post to |
| `events.rank-up.min-rank-id` | Only post if the player's new rank ID ≥ this value. `0` = every rank |
| `events.<key>.dm-linked-player` | DM the player on Discord if their account is linked. Only `rank-up`, `prestige` and `rebirth` carry it. A DM that Discord refuses — the player has DMs off, or shares no server with the bot — is skipped quietly |
| `chat-sync.enabled` | Enable bidirectional chat sync between Minecraft and a Discord channel |
| `chat-sync.channel-id` | Numeric ID of the Discord channel used for chat sync |
| `chat-sync.required-role-id` | Discord role ID required to relay messages to Minecraft. Leave empty to allow everyone |
| `chat-sync.mc-to-discord-format` | Format for messages sent from Minecraft to Discord |
| `chat-sync.discord-to-mc-format` | MiniMessage format for messages sent from Discord to Minecraft |
| `leaderboards.schedule` | `HOURLY`, `DAILY`, or `WEEKLY` |
| `leaderboards.post-time` | `HH:mm` (24-hour, in the `time.timezone` from X-Prison's [config.yml](config.yml); 2.0.2+) — when the daily/weekly post fires |
| `leaderboards.top` | How many entries per leaderboard |
| `leaderboards.boards` | Which leaderboards to post: `RANK`, `PRESTIGE`, `REBIRTH`, `GANGS` |
| `leaderboards.currencies` | Internal currency names to include as leaderboard boards |
| `leaderboards.persistent-messages` | `true` = edit existing leaderboard messages in-place instead of re-posting. Message IDs are stored in `leaderboard-message-ids.yml` |
| `account-linking.code-expiry-seconds` | How long a pending link code stays valid |
| `account-linking.max-attempts-per-hour` | Max `/link` attempts per Discord user per hour. `0` disables rate limiting |
| `role-sync.rank-roles` | Map of rank ID → Discord role ID. Assigned when a player reaches that rank |
| `role-sync.prestige-roles` | Map of prestige ID → Discord role ID |
| `role-sync.rebirth-roles` | Map of rebirth ID → Discord role ID |
| `role-sync.linked-role-id` | Discord role ID granted to any player who links their account. Removed on unlink when `remove-on-unlink` is `true`. Leave empty to disable |
| `role-sync.remove-on-unlink` | `true` = strip all milestone roles and the linked role when a player unlinks |
| `presence.activity-type` | Bot status type: `PLAYING`, `WATCHING`, `LISTENING`, or `COMPETING` |
| `presence.text` | Bot status text. Built-in placeholders: `{online}`, `{max}` |
| `server-health.enabled` | Enable the server health monitor |
| `server-health.webhook` | Webhook URL to receive TPS/memory alert embeds |
| `server-health.check-interval-seconds` | How often (seconds) to sample TPS and memory (minimum: 10) |
| `server-health.tps-alert.threshold` | Fire an alert when the 1-minute TPS average drops below this value |
| `server-health.tps-alert.cooldown-seconds` | Minimum seconds between repeated TPS alerts |
| `server-health.memory-alert.threshold-percent` | Fire an alert when JVM heap usage exceeds this percentage of max heap |
| `server-health.memory-alert.cooldown-seconds` | Minimum seconds between repeated memory alerts |

### Creating webhooks

In Discord: go to any text channel → **Edit Channel → Integrations → Webhooks → New Webhook**. Copy the URL and paste it as the value for the relevant key under `webhooks:`.

| Webhook key | Used for |
|---|---|
| `progression` | Rank-up, prestige, rebirth, pickaxe level-up, pickaxe quality, milestones |
| `gangs` | Gang create, disband, join, leave, ownership transfer |
| `engagement` | Battle pass, quests, daily rewards |
| `votes` | Votes from NuVotifier or VotingPlugin |
| `moderation` | Punishments — put this where players cannot read it |
| `bosses` | Mega Boss fights and mine boss kills (needs X-Prison Bosses) |
| `mines` | Mine reset |
| `multipliers` | Multiplier received, bomb explode |
| `connections` | Player join, player leave |

---

## Event Notifications

Each event posts a customizable embed to its configured webhook channel.

| Event key | Default | Trigger |
|---|---|---|
| `rank-up` | Enabled | Player ranks up |
| `prestige` | Enabled | Player prestiges |
| `rebirth` | Enabled | Player is reborn |
| `pickaxe-level-up` | Enabled | Player's pickaxe gains a level |
| `gang-create` | Enabled | A new gang is created |
| `gang-disband` | Enabled | A gang is disbanded |
| `gang-join` | Disabled | A player joins a gang |
| `gang-leave` | Disabled | A player leaves a gang |
| `mine-reset` | Disabled | A mine resets (high-frequency — disabled by default) |
| `multiplier-received` | Enabled | A player receives a multiplier bomb |
| `global-multiplier-set` | Enabled | A server-wide multiplier is set |
| `bomb-explode` | Disabled | A bomb explodes (very high-frequency — disabled by default) |
| `pickaxe-quality-upgrade` | Enabled | A player upgrades their pickaxe's quality tier |
| `milestone-reached` | Enabled | A player reaches a milestone |
| `gang-ownership-transfer` | Enabled | A gang changes leader |
| `battlepass-tier-up` | Disabled | A player reaches a new battle pass tier |
| `battlepass-season-reset` | Enabled | A new battle pass season starts |
| `quest-complete` | Disabled | A player completes a quest |
| `quest-claim` | Disabled | A player claims a quest reward |
| `daily-reward-claim` | Disabled | A player claims their daily reward |
| `vote` | Disabled | A player votes (needs NuVotifier or VotingPlugin) |
| `punishment` | Disabled | A player is punished (needs AdvancedBan or EssentialsX) |
| `mega-boss-start` | Disabled | A Mega Boss fight starts, with its health and fighters (needs X-Prison Bosses) |
| `mega-boss-killed` | Disabled | The Mega Boss is slain: final blow and the top three (needs X-Prison Bosses) |
| `mega-boss-escaped` | Disabled | The Mega Boss runs out the clock; a fight an admin calls off is not posted (needs X-Prison Bosses) |
| `boss-kill` | Disabled | A player kills a mine boss. `rarities: [ legendary ]` limits it to the rarities listed; empty posts every kill (needs X-Prison Bosses) |
| `player-join` | Enabled | A player joins the server |
| `player-leave` | Enabled | A player leaves the server |

---

## Embed Customization

Each event type has its own YAML template file in `plugins/X-Prison/addons/Discord/embeds/`. Files are extracted from the JAR on first run and can be edited freely. Run `/xpdiscord reload` to apply changes without restarting.

### Template format

```yaml
color: "#FFD700"
title: "⬆️ Rank Up!"
description: "**{player}** ranked up to **{new_rank}**!"
thumbnail: true          # show the player's Minecraft head
footer: "X-Prison"
show-timestamp: true
fields:
  - name: "Rank"
    value: "{old_rank} → {new_rank}"
    inline: true
  - name: "Rank ID"
    value: "#{rank_id}"
    inline: true
```

| Field | Description |
|---|---|
| `color` | Hex colour code for the embed accent bar |
| `title` | Embed title |
| `description` | Main body text |
| `thumbnail` | `true` = show the player's head as a thumbnail |
| `footer` | Footer text |
| `show-timestamp` | `true` = include the current time in the embed |
| `fields` | List of embed fields — each has `name`, `value`, and `inline` |

### Default embed appearances

| Template file | Color | Default title |
|---|---|---|
| `rank-up.yml` | `#FFD700` (gold) | ⬆️ Rank Up! |
| `prestige.yml` | `#9C27B0` (purple) | ⭐ Prestige! |
| `rebirth.yml` | `#F44336` (red) | 🔥 Rebirth! |
| `pickaxe-level-up.yml` | `#607D8B` (blue-grey) | ⛏️ Pickaxe Level Up! |
| `gang-create.yml` | `#4CAF50` (green) | ⚔️ New Gang Created! |
| `gang-disband.yml` | `#F44336` (red) | 💀 Gang Disbanded! |
| `gang-join.yml` | `#8BC34A` (light green) | 🤝 Player Joined Gang! |
| `gang-leave.yml` | `#FF9800` (orange) | 👋 Player Left Gang! |
| `mine-reset.yml` | `#795548` (brown) | 🪨 Mine Reset! |
| `multiplier-received.yml` | `#2196F3` (blue) | ✨ Multiplier Received! |
| `bomb-explode.yml` | `#FF5722` (deep orange) | 💣 Bomb Exploded! |
| `player-join.yml` | `#43B581` (green) | ✅ Player Joined |
| `player-leave.yml` | `#F04747` (red) | ❌ Player Left |
| `leaderboard.yml` | `#FFD700` (gold) | 🏆 {category} Leaderboard |

### Built-in placeholders

All `{placeholder}` tokens are replaced when the embed is built. Rank and prestige prefixes are automatically stripped of Minecraft color codes.

| Placeholder | Available in |
|---|---|
| `{player}`, `{player_uuid}` | All events with a player |
| `{old_rank}`, `{new_rank}`, `{rank_id}` | `rank-up` |
| `{balance}`, `{currency_name}` | `rank-up` — the player's balance in `primary-currency` |
| `{old_prestige}`, `{new_prestige}`, `{prestige_id}` | `prestige` |
| `{old_rebirth}`, `{new_rebirth}`, `{rebirth_id}` | `rebirth` |
| `{old_level}`, `{new_level}` | `pickaxe-level-up` |
| `{gang_name}` | `gang-create`, `gang-join`, `gang-leave`, `gang-disband` |
| `{member_count}` | `gang-disband`, `gang-join`, `gang-leave` |
| `{reason}` | `gang-leave` (`KICKED` / `VOLUNTARY` / `DISBANDED`) |
| `{mine_name}`, `{total_blocks}`, `{player_count}` | `mine-reset` |
| `{multiplier}`, `{duration}`, `{currency_name}` | `multiplier-received` |
| `{bomb_name}`, `{blocks_affected}` | `bomb-explode` |

### PlaceholderAPI in embed templates

If [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed, you can use any `%placeholder%` directly in embed template files. PAPI expansion happens after `{var}` substitution, so both syntaxes work together in the same string:

```yaml
description: "**{player}** (%luckperms_prefix%) ranked up to **{new_rank}**!"
```

Player-specific placeholders use the player who triggered the event. Events without a player (e.g. `mine-reset`) do not expand player-specific PAPI placeholders.

---

## Chat Sync

Bidirectional chat bridge between Minecraft and a Discord text channel.

### Setup

1. Set `chat-sync.enabled: true` and `chat-sync.channel-id` to your Discord channel ID.
2. Go to the [Discord Developer Portal](https://discord.com/developers/applications) → your app → **Bot → Privileged Gateway Intents** and enable **Message Content Intent**. This is required to read messages from Discord.
3. Run `/xpdiscord reload`.

> **Important:** If you enable `chat-sync` without enabling the **Message Content Intent** in the Developer Portal, the bot will fail to connect. The console will show a clear error explaining exactly what to fix.

### MC → Discord

Every Minecraft chat message is forwarded to the configured channel using `mc-to-discord-format`. Available placeholders: `%player%`, `%message%` (the 1.x `{player}` spelling still works). Supports PlaceholderAPI if installed.

Players cannot ping your Discord server through this: `@everyone`, `@here` and every user, role and channel mention are neutralised, and Discord markdown in what a player types is escaped. Your own formatting in the format string is left alone.

```yaml
mc-to-discord-format: "[%player%] %message%"
# With PlaceholderAPI:
mc-to-discord-format: "[%xprison_rank_prefix%%player%] %message%"
```

### Discord → MC

Every message sent in the configured Discord channel (by non-bot users) is broadcast in-game using `discord-to-mc-format` in [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format. Available placeholders: `%username%` (Discord display name), `%message%` (the 1.x `{username}` spelling still works).

```yaml
discord-to-mc-format: "<aqua>[Discord]</aqua> <white>%username%</white><gray>: %message%</gray>"
```

User-supplied content is automatically sanitized — Discord users cannot inject MiniMessage tags into in-game chat.

### Restricting who can relay messages

Set `chat-sync.required-role-id` to a Discord role ID to allow only members with that role to have their messages relayed to Minecraft. Leave it empty (`""`) to allow everyone. This is useful if you want to restrict in-game chat bridging to trusted members (e.g. verified players or subscribers).

```yaml
chat-sync:
  required-role-id: "123456789012345678"
```

---

## Bot Presence

The bot updates its Discord status on a configurable interval.

```yaml
presence:
  enabled: true
  update-interval-seconds: 30
  activity-type: WATCHING       # PLAYING, WATCHING, LISTENING, COMPETING
  text: "{online} players online"
```

Built-in placeholders: `{online}` (current online count), `{max}` (max player count). Also supports server-level PlaceholderAPI placeholders (no player context) if PAPI is installed:

```yaml
text: "{online} / {max} online | %server_tps_1%TPS"
```

---

## Account Linking

Players can link their Minecraft account to their Discord account. Once linked, they receive Discord DMs for progression events (if `dm-linked-player: true`) and qualify for automatic role sync.

### Linking flow

1. **In-game**: player runs `/discord link`
2. A 6-digit code is shown in chat with its expiry time (default 5 minutes)
3. **In Discord**: player runs `/link <code>` in any channel
4. The bot replies privately confirming the link; in-game the player sees a success message
5. The link is stored permanently in an SQLite database in the addon's data folder

### In-game commands

The default command name is `/discord`. You can change it (and add aliases) via `commands.player-command` and `commands.player-command-aliases` in `config.yml` — a server restart is required.

| Command | Description |
|---|---|
| `/discord link` | Generate a link code |
| `/discord unlink` | Remove your linked account |
| `/discord status` | Show your current link status |
| `/discord help` | Show usage instructions |

### Brute-force protection

By default, each Discord user is limited to **5 `/link` attempts per hour**. After that limit is reached, they receive an error until the one-hour window resets. Configure or disable this via `account-linking.max-attempts-per-hour` (`0` = unlimited).

---

## Role Sync

Automatically assigns Discord roles when players reach rank, prestige, or rebirth milestones.

**Milestone model:** roles are only ever added, never removed. A player at rank 20 keeps both the rank-10 and rank-20 roles.

**Catch-up sync:** when a player links their account for the first time, all milestone roles they have already earned are granted immediately — including the linked role.

### Setup

1. Set `role-sync.enabled: true`.
2. Right-click a Discord role → **Copy Role ID** (requires Developer Mode) and paste it into the config:

```yaml
role-sync:
  enabled: true
  rank-roles:
    10: "123456789012345678"   # role assigned at rank ID 10
    20: "234567890123456789"   # role assigned at rank ID 20
  prestige-roles:
    1: "345678901234567890"
  rebirth-roles:
    1: "456789012345678901"
  # Optional: role granted to everyone who links their account
  linked-role-id: "567890123456789012"
  # Optional: strip all roles when a player unlinks
  remove-on-unlink: false
```

3. The bot must have the **Manage Roles** permission, and the bot's own role must be positioned above any roles it assigns in the server's role list.

### Linked role

Set `role-sync.linked-role-id` to automatically grant a "Verified" or "Linked" role to every player who connects their Minecraft account. This is useful as a gate for member-only Discord channels. The role is also assigned on admin force-link.

If `remove-on-unlink: true`, the linked role is removed along with all earned milestone roles when a player runs `/discord unlink` or an admin runs `/xpdiscord unlink`.

### Role cleanup on unlink

By default, roles are never removed (`remove-on-unlink: false`). Set it to `true` to strip all configured milestone roles (rank, prestige, rebirth) and the linked role when a player unlinks. This prevents departed players from retaining roles indefinitely.

---

## Discord Slash Commands

Guild-scoped slash commands are registered on bot startup (no propagation delay).

| Command | Description |
|---|---|
| `/link <code>` | Confirm account linking (ephemeral reply — only you see it) |
| `/prison player <name>` | Show a player's rank, prestige, and rebirth with their Minecraft head |
| `/prison top <category>` | Top-10 leaderboard for `rank`, `prestige`, `rebirth`, or `gang` |
| `/prison mine <name>` | Mine fill percentage and block counts |
| `/prison gang <name>` | Gang owner, value, and member count |
| `/prison server` | Online count, TPS, and mine count |
| `/prison health` | X-Prison's own config findings and startup warnings, with TPS and memory |

### Access control

By default all `/prison` commands are available to every member of the server. To restrict them to a specific role, set `commands.required-role-id` to that role's ID. Users without the role receive an ephemeral error.

```yaml
commands:
  required-role-id: "123456789012345678"   # leave empty to allow everyone
  cooldown-seconds: 5                       # per-user cooldown; 0 = disabled
```

---

## Config Diagnostics

X-Prison lints every module's config as it loads and records what it complained about while
starting. Both used to live in a console line you scrolled past on the way to "Done".

The addon posts them to Discord when the bot connects, errors first, each naming the file it came
from — and posts **nothing at all** when the config is clean, so silence keeps meaning "fine".
`/prison health` asks for the same thing on demand.

```yaml
diagnostics:
  enabled: true
  post-on-startup: true
  # Leave empty to reuse server-health.webhook.
  webhook: ""
  include-warnings: true
  max-findings: 10
```

| Option | Description |
|---|---|
| `diagnostics.enabled` | Master switch for both the startup post and `/prison health` |
| `diagnostics.post-on-startup` | Post once when the bot connects after a restart |
| `diagnostics.webhook` | Channel to post to. Empty reuses `server-health.webhook` |
| `diagnostics.include-warnings` | Errors are always reported; set `false` to leave warnings out |
| `diagnostics.max-findings` | Cap, so a badly broken config cannot flood one embed |

---

## Votes and Punishments

Both relays read an event from a plugin the addon does not ship with, so nothing is registered
unless that plugin is actually installed — and both are **off by default**.

| Relay | Works with |
|---|---|
| `vote` | NuVotifier, VotingPlugin |
| `punishment` | AdvancedBan; EssentialsX mutes and jailings |

LiteBans is not supported: it publishes its events through its own API rather than Bukkit's, which
cannot be read without shipping its library.

The four boss relays work the same way with the **X-Prison Bosses** addon: they are registered only
when Bosses is installed and enabled, and are off by default.

> Point `webhooks.moderation` at a staff channel. A punishment embed names the player, the staff
> member and the reason.

---

## Disabled Worlds

Every gameplay relay honours the core's `disabled-worlds` list in `plugins/X-Prison/config.yml`. If
X-Prison is switched off in your hub, a rank-up earned there is not posted to Discord.

Joins and quits are deliberately exempt — logging in inside a hub is still logging in.

---

## Leaderboard Scheduler

Automatically posts leaderboard embeds to the configured channel on a recurring schedule.

- **`DAILY`** — once per day at `leaderboards.post-time` (e.g. `18:00`)
- **`HOURLY`** — every hour
- **`WEEKLY`** — once per week at `leaderboards.post-time`

One embed is posted per board with a gap between posts to stay under Discord's rate limits. Trigger a manual post at any time with `/xpdiscord leaderboard`.

The startup log shows the next scheduled post time:
```
[Discord] Leaderboard scheduler started — next post in 3h 42m (scheduled time: 18:00).
```

### Persistent messages

With `leaderboards.persistent-messages: true` (the default), the scheduler **edits** the existing Discord message each time instead of sending a new one. This keeps the leaderboard channel clean — a single pinned message per board that updates in place rather than filling up with duplicates.

Discord message IDs are saved to `leaderboard-message-ids.yml` in the addon's data folder so they survive server restarts. If a saved message is deleted in Discord, the scheduler automatically sends a new one and saves the new ID.

---

## Server Health Monitor

Monitors server TPS and JVM memory usage and fires a webhook embed when configurable thresholds are breached. Useful for ops teams who want an automatic Discord ping before lag becomes player-visible.

### Setup

1. Create a webhook in a private admin-only Discord channel (or use an existing one).
2. Paste the URL under `server-health.webhook`.
3. Set `server-health.enabled: true`.
4. Run `/xpdiscord reload`.

```yaml
server-health:
  enabled: true
  webhook: "https://discord.com/api/webhooks/..."
  check-interval-seconds: 30
  tps-alert:
    enabled: true
    threshold: 17.0       # alert when 1-min TPS drops below this
    cooldown-seconds: 300
  memory-alert:
    enabled: true
    threshold-percent: 85
    cooldown-seconds: 300
```

### Alerts

| Alert | Condition | Embed color |
|---|---|---|
| **Low TPS** | 1-minute TPS average drops below `tps-alert.threshold` | 🔴 Red-orange (`#FF5722`) |
| **High Memory** | JVM heap usage exceeds `memory-alert.threshold-percent`% of max heap | 🟠 Orange (`#FF9800`) |

Each alert includes the current value, the configured threshold, and a timestamp.

### Cooldowns

To avoid flooding the channel, each alert type has its own cooldown (`cooldown-seconds`). After an alert fires, no further alerts of the same type are sent until the cooldown expires — even if the condition persists. Set to `0` to disable cooldowns.

---

## Admin Commands

All admin commands require the `xprison.admin` permission. The default command name is `/xpdiscord`. You can change it (and add aliases) via `commands.admin-command` and `commands.admin-command-aliases` in `config.yml` — a server restart is required.

| Command | Description |
|---|---|
| `/xpdiscord reload` | Reload `discord.yml`, `discord-messages.yml`, and all embed templates — no bot restart |
| `/xpdiscord status` | Show bot connection state, webhook queue depth, and linked account count |
| `/xpdiscord leaderboard` | Post all leaderboard embeds immediately |
| `/xpdiscord link <player> <discord-id>` | Force-link a player to a Discord account (bypasses the code flow) |
| `/xpdiscord unlink <player>` | Remove a player's linked Discord account |

**What a reload cannot apply.** The gateway connection is opened once, with the intents it needs decided at that moment, so three settings need a full server restart and the console tells you when you have changed one: `bot.token`, `bot.guild-id`, and turning `chat-sync.enabled` on or off. Command names and aliases are registered at startup and need a restart too. Everything else — webhooks, role mappings, intervals, thresholds, cooldowns, the required role, every message and every embed — takes effect on `/xpdiscord reload`.

---

## Delivery Queue

All webhook sends go through an internal queue (capacity: 500) on a single background thread. If Discord is temporarily unavailable, each send is retried up to 3 times with exponential backoff (1 s → 2 s → 4 s). After 3 failed attempts a warning is logged. The queue drains cleanly on server shutdown.

---

## Messages

Every message the addon sends to players — including `/discord` command responses, error messages, and all admin command output — is fully customisable in `plugins/X-Prison/addons/Discord/discord-messages.yml`. Run `/xpdiscord reload` after editing; no server restart needed.

Messages are written in [MiniMessage](https://docs.advntr.dev/minimessage/format.html), the same syntax the rest of X-Prison uses: `<green>`, `<#55ffaa>`, `<bold>`. Placeholders are `%percent%`, and `%prefix%` is the `prefix` line at the top of the file.

Three things worth knowing:

- **Every key is a whole line.** Nothing is added to it by the addon, so what you write is what the player sees.
- **`%prefix%` goes where you want it** — including nowhere. The indented status and usage lines ship without it on purpose.
- **A blank value sends nothing at all.** That is how you silence one message without touching anything else.

To write a literal `<` — in a usage line, say — escape it as `\<`.

```yaml
prefix: "<dark_gray>[<aqua>Discord<dark_gray>]<reset> "

link:
  already-linked: "%prefix%<yellow>Already linked to <aqua>%discord_name%<yellow>."
  code-generated: "%prefix%<green>Go to Discord and run <aqua>/link %code%<green>. <gray>(Expires in %expiry%)"

unlink:
  success: "%prefix%<green>Discord account unlinked."
  not-linked: "%prefix%<red>You have no linked Discord account."

status:
  linked: "%prefix%<green>Linked to <aqua>%discord_name% <green>since <gray>%date%<green>."
  not-linked: "%prefix%<gray>Not linked. Run <aqua>/%command% link <gray>to connect."

admin:
  status-bot-online: "  <gray>Bot: <green>ONLINE"
  status-bot-offline: "  <gray>Bot: <red>OFFLINE"

disabled: "%prefix%<red>Discord sync is currently disabled."
```

`link.not-found` and `link.expired` are the two the **bot** replies with in Discord, not in game — Discord renders no formatting, so tags are stripped from those before they are sent.

Upgrading from 1.x converts your file for you; see [Upgrading from 1.x to 2.0.0](#upgrading-from-1x-to-200).

---

## Debug Mode

Set `debug: true` in `discord.yml` and run `/xpdiscord reload` to enable verbose logging. No restart needed — the flag is read live.

Debug output includes:
- Each webhook delivery attempt, retry, and success
- Each leaderboard board build
- Role sync decisions (including why a role was skipped)
- Chat sync messages as they're forwarded in both directions
- Account link code generation and confirmation details
- Bot startup steps (intents, slash command registration, webhook clients)

> Disable debug mode once your issue is resolved — it produces a large amount of output.

---

## Troubleshooting

**Bot fails to connect / console shows login error**
- Double-check `bot.token` — a single extra space causes login failure.
- If the error mentions `4004` or "invalid token", generate a fresh token in the Developer Portal.
- If it mentions `4014` or "disallowed intent", enable **Server Members Intent** (and **Message Content Intent** if chat-sync is on) in the Developer Portal → your app → Bot → Privileged Gateway Intents.

**No embeds appearing in Discord**
- Confirm the webhook URL is correct and the channel still exists.
- Check that `events.<key>.enabled: true` and `webhook` matches a key under `webhooks:`.
- Run `/xpdiscord status` to verify the bot shows as connected.
- The bot needs **Send Messages** and **Embed Links** permissions in the channel.

**Leaderboards not posting**
- Ensure `leaderboard-channel-id` is set to a valid channel ID (right-click the channel → Copy Channel ID).
- Check that the bot has **Send Messages** and **Embed Links** permissions in that channel.
- Use `/xpdiscord leaderboard` for an immediate test post and watch the console for errors.
- If a currency board says "currency not found", verify the name in `leaderboards.currencies` matches the internal currency name exactly.

**Chat sync not working**
- Verify `chat-sync.enabled: true` and `chat-sync.channel-id` is set.
- If Discord messages are not appearing in-game, check that **Message Content Intent** is enabled in the Developer Portal.
- If MC messages are not appearing in Discord, confirm the bot has **Send Messages** permission in the chat-sync channel.
- Check that `chat-sync.channel-id` is the channel ID, not the channel name.

**Slash commands not showing in Discord**
- Commands are guild-scoped and appear within seconds of the bot connecting. If they're missing, verify `bot.guild-id` is correct.
- Re-invite the bot using the OAuth2 URL Generator with the `applications.commands` scope if needed.

**Role sync not working**
- Ensure `role-sync.enabled: true` and the player has a linked account (`/discord status`).
- The bot's own Discord role must be positioned **above** the roles it assigns in the server's role list.
- The bot needs the **Manage Roles** permission.
- Role IDs must be numeric (right-click the role → **Copy Role ID** with Developer Mode on).

**Link code expired**
- Increase `account-linking.code-expiry-seconds` in config.
- The player runs `/discord link` again to generate a fresh code.

**`/xpdiscord reload` reloads config but bot stays offline**
- Reload refreshes config and embed templates only — it does not retry the JDA login. If the bot failed to connect on startup, fix the cause (token, intents) and restart the server.

**Health monitor alerts not appearing**
- Verify `server-health.enabled: true` and that `server-health.webhook` is set to a valid webhook URL (not `REPLACE_ME`).
- The console will print a warning on startup if health monitoring is enabled but the webhook URL is missing.
- If TPS or memory are well within thresholds, no alerts fire — use a very high TPS threshold (e.g. `20.0`) temporarily to confirm the pipeline is working.
- If an alert fired recently, the cooldown may be suppressing further alerts — check `cooldown-seconds`.

**Leaderboard channel filling up with duplicates after upgrade**
- Set `leaderboards.persistent-messages: true` (the default). The scheduler will edit its last message from then on. You can manually delete old messages in Discord before enabling persistent mode to keep the channel tidy.

**Getting more detail on any issue**
- Set `debug: true` in `discord.yml` and run `/xpdiscord reload`. Debug output logs every decision the addon makes, which usually pinpoints the problem quickly. Remember to set it back to `false` afterwards.
