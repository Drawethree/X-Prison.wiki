# Discord Sync Addon

The Discord Sync addon is an optional premium add-on for X-Prison that connects your Minecraft server to a Discord server in real time. It posts event notifications via webhooks, schedules automatic leaderboard posts, lets players link their Minecraft and Discord accounts, and exposes Discord slash commands for querying server data — all without any external hosting or bots beyond your own Discord application.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | `2026.2.2.4-BETA` or newer |
| **Java 17+** | Required |
| **Paper / Spigot / Folia** | 1.13 – latest |
| **Discord Bot Application** | A bot token from the [Discord Developer Portal](https://discord.com/developers/applications) |

---

## Installation

1. Download `X-Prison-Discord-*.jar` from your purchase platform.
2. Place the JAR inside `plugins/X-Prison/addons/`.
3. Restart the server (do not use `/reload`).
4. The addon starts in **degraded mode** and prints a setup guide to console — no crash, but no bot connection yet:
   ```
   [Discord Sync] X-Prison Discord Sync — SETUP REQUIRED
   [Discord Sync] Edit plugins/X-Prison/addons/discord/config.yml
   [Discord Sync] Set: bot.token, bot.guild-id, webhooks.*
   [Discord Sync] Then run: /xpdiscord reload
   ```
5. Edit `plugins/X-Prison/addons/discord/config.yml` (see [Configuration](#configuration) below).
6. Run `/xpdiscord reload` — the bot connects and the addon goes fully live.

> The admin command `/xpdiscord` is always active even in degraded mode so you can reload without restarting the server.

---

## Creating a Discord Bot

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click **New Application**.
2. Go to the **Bot** tab → **Reset Token** → copy the token into `bot.token` in the config.
3. Under **Privileged Gateway Intents**, enable **Server Members Intent**.
4. Go to **OAuth2 → URL Generator**, tick `bot` and `applications.commands`, then tick the **Send Messages** and **Use Slash Commands** permissions. Open the generated URL to invite the bot to your server.
5. Copy your Discord server's ID (right-click the server icon → **Copy Server ID** with Developer Mode on) into `bot.guild-id`.

---

## Configuration

The addon generates its config at `plugins/X-Prison/addons/discord/config.yml`:

```yaml
bot:
  token: "REPLACE_ME"
  guild-id: "REPLACE_ME"

webhooks:
  progression: "REPLACE_ME"
  gangs: "REPLACE_ME"
  mines: "REPLACE_ME"
  multipliers: "REPLACE_ME"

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

  bomb-explode:
    enabled: false
    webhook: multipliers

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

account-linking:
  enabled: true
  code-expiry-seconds: 300

role-sync:
  enabled: false
  rank-roles:
    10: "ROLE_ID_HERE"
  prestige-roles:
    1: "ROLE_ID_HERE"
```

### Key options

| Option | Description |
|---|---|
| `bot.token` | Your Discord bot token from the Developer Portal |
| `bot.guild-id` | The numeric ID of your Discord server |
| `webhooks.*` | Webhook URLs created in Discord channel settings. Each key is a logical name referenced by events |
| `leaderboard-channel-id` | Numeric ID of the channel where leaderboard embeds are posted |
| `primary-currency` | Internal currency name used for the balance field in rank-up embeds |
| `events.<key>.enabled` | Whether this event fires a Discord notification |
| `events.<key>.webhook` | Which webhook key (from `webhooks:`) to post to |
| `events.rank-up.min-rank-id` | Only post if the player's new rank ID is ≥ this value. Set to `0` to post for every rank |
| `events.<key>.dm-linked-player` | Send a Discord DM to the player if their account is linked (progression events only) |
| `leaderboards.schedule` | `HOURLY`, `DAILY`, or `WEEKLY` |
| `leaderboards.post-time` | `HH:mm` (24-hour, server local time) — when the daily/weekly post fires |
| `leaderboards.top` | How many entries per leaderboard |
| `leaderboards.boards` | Which leaderboards to post: `RANK`, `PRESTIGE`, `REBIRTH`, `GANGS` |
| `leaderboards.currencies` | Internal currency names to include as leaderboard boards |
| `account-linking.code-expiry-seconds` | How long a pending `/discord link` code remains valid |
| `role-sync.rank-roles` | Map of rank ID → Discord role ID. Assigned when a player reaches that rank |
| `role-sync.prestige-roles` | Map of prestige ID → Discord role ID |

### Creating webhooks

In Discord, go to any text channel → **Edit Channel → Integrations → Webhooks → New Webhook**. Copy the URL and paste it as the value for the relevant key under `webhooks:`.

---

## Event Notifications

Each event posts a fully customizable embed to the configured webhook channel.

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
| `mine-reset` | Disabled | A mine resets (high-frequency — off by default) |
| `multiplier-received` | Enabled | A global multiplier is activated |
| `bomb-explode` | Disabled | A bomb explodes in a mine |

---

## Embed Customization

Each event type has its own YAML template file in `plugins/X-Prison/addons/discord/embeds/`. These are extracted from the JAR on first run and can be edited freely. Run `/xpdiscord reload` to pick up changes without restarting.

### Template format

```yaml
color: "#FFD700"
title: "⬆️ Rank Up!"
description: "**{player}** ranked up to **{new_rank}**!"
thumbnail: true          # show the player's Minecraft head (from Crafatar)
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
| `color` | Hex colour code for the embed left bar |
| `title` | Embed title text |
| `description` | Main embed body text |
| `thumbnail` | `true` = show the player's Minecraft head as a thumbnail image |
| `footer` | Footer text |
| `show-timestamp` | `true` = include the current time in the embed footer |
| `fields` | List of embed field objects — each has `name`, `value`, and `inline` |

### Available placeholders

All `{placeholder}` tokens are replaced with live values when the embed is built.

| Placeholder | Available in |
|---|---|
| `{player}` | All events |
| `{player_uuid}` | All events |
| `{old_rank}`, `{new_rank}`, `{rank_id}` | `rank-up` |
| `{balance}`, `{currency_name}` | `rank-up` |
| `{old_prestige}`, `{new_prestige}`, `{prestige_id}` | `prestige` |
| `{old_rebirth}`, `{new_rebirth}`, `{rebirth_id}` | `rebirth` |
| `{old_level}`, `{new_level}` | `pickaxe-level-up` |
| `{gang_name}` | `gang-create`, `gang-join`, `gang-leave` |
| `{gang_name}`, `{member_count}` | `gang-disband`, `gang-join`, `gang-leave` |
| `{reason}` | `gang-leave` (`KICKED` / `VOLUNTARY` / `DISBANDED`) |
| `{mine_name}`, `{total_blocks}`, `{player_count}` | `mine-reset` |
| `{multiplier}`, `{duration}`, `{currency_name}` | `multiplier-received` |
| `{bomb_name}`, `{blocks_affected}` | `bomb-explode` |
| `{category}`, `{entries}` | `leaderboard` |

Rank and prestige prefixes in placeholders are automatically stripped of Minecraft color codes before being inserted into embeds.

---

## Account Linking

Players can link their Minecraft account to their Discord account. Once linked, they receive Discord DMs for progression events (if `dm-linked-player: true`) and are eligible for role sync.

### Linking flow

1. **In-game**: the player runs `/discord link`
2. A 6-digit code is generated and shown in chat with an expiry time (default 5 minutes)
3. **In Discord**: the player runs `/link <code>` in any channel the bot can see
4. The bot confirms the link in a private (ephemeral) reply and sends a success message in-game
5. The link is stored permanently in SQLite (`plugins/X-Prison/addons/discord/discord-links.db`)

### In-game commands

| Command | Description |
|---|---|
| `/discord link` | Generate a link code |
| `/discord unlink` | Remove your linked Discord account |
| `/discord status` | Show your current link status |

---

## Discord Slash Commands

Guild-scoped slash commands are registered instantly on bot startup (no 1-hour propagation delay).

| Command | Description |
|---|---|
| `/link <code>` | Confirm account linking (ephemeral reply) |
| `/prison player <name>` | Show a player's rank, prestige, rebirth, and currency balances |
| `/prison top <category>` | Show a top-10 leaderboard for `rank`, `prestige`, `rebirth`, or a currency name |
| `/prison mine <name>` | Show a mine's current fill percentage and block counts |
| `/prison gang <name>` | Show a gang's owner, value, and member list |
| `/prison server` | Show online player count, TPS, and active multipliers |

---

## Leaderboard Scheduler

The scheduler automatically posts leaderboard embeds to the configured channel on a recurring schedule.

- **`DAILY`** — posts once per day at `leaderboards.post-time` (e.g. `18:00`)
- **`HOURLY`** — posts every hour at `:00`
- **`WEEKLY`** — posts once per week (Monday) at `leaderboards.post-time`

One embed is posted per board with a 1.5-second gap between them to stay under Discord's rate limits. Trigger a manual post at any time with `/xpdiscord leaderboard`.

---

## Admin Commands

All admin commands require the `xprison.admin` permission.

| Command | Description |
|---|---|
| `/xpdiscord reload` | Reload `config.yml`, `messages.yml`, and all embed templates — no bot restart |
| `/xpdiscord status` | Show bot connection state, delivery queue depth, and linked account count |
| `/xpdiscord leaderboard` | Post all configured leaderboard embeds immediately |
| `/xpdiscord link <player> <discord-id>` | Force-link a player to a Discord account (bypasses the code flow) |
| `/xpdiscord unlink <player>` | Remove a player's linked Discord account |

---

## Delivery Queue

All webhook sends go through an internal queue (capacity: 500) with a single background worker thread. If Discord is temporarily unavailable, each send is retried up to 3 times with exponential backoff (1 s → 2 s → 4 s). Failed deliveries after 3 attempts are logged as warnings. The queue is drained cleanly when the server shuts down.

---

## Messages

Player-facing messages (the `/discord` command responses) are fully customizable in `plugins/X-Prison/addons/discord/messages.yml`. Run `/xpdiscord reload` after editing.

---

## Troubleshooting

**Bot goes offline / never connects after reload**
- Double-check `bot.token` — even a single extra space will cause a login failure.
- Make sure the bot is in your server and the **Server Members Intent** is enabled in the Developer Portal.
- Check the console for `Discord bot login failed:` errors.

**No embeds appearing in Discord**
- Confirm the webhook URL is correct and the channel still exists.
- Check that the event is `enabled: true` and the `webhook` key matches a key under `webhooks:`.
- Run `/xpdiscord status` and verify the bot shows as `ONLINE`.

**Slash commands not showing in Discord**
- Commands are guild-scoped and should appear within a few seconds of the bot connecting. If they don't, check that `bot.guild-id` is the correct server ID.
- Ensure the bot has the `applications.commands` scope (re-invite with the URL from the OAuth2 page if needed).

**Link code expired**
- Increase `account-linking.code-expiry-seconds` in the config.
- The player just needs to run `/discord link` again to get a new code.

**`/xpdiscord reload` says config reloaded but bot is still offline**
- The bot only connects once. If it failed to connect on startup (wrong token, etc.), fix the token and restart the server — reload only refreshes config and embed templates, it does not re-attempt the JDA login.
