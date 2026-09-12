# Battle Pass

The Battle Pass module adds a **seasonal progression track** on top of the rest of the plugin. Players earn Battle Pass **XP** from quests, daily rewards, prestiges and rebirths, climbing **tiers** that grant rewards on two parallel tracks: a **Free** track everyone gets, and a **Premium** track unlocked by permission or your store. When a season ends you start a new one and progress resets — giving players a fresh reason to grind every month.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Tracks | Free + Premium |
| Tiers | **Unlimited** (set `max-tier`) |
| XP curve | `base + (tier - 1) × increment`, with optional per-tier overrides |
| XP sources | Quests, daily rewards, prestige, rebirth (and the API) |
| Premium unlock | Permission or `/bp setpremium` |
| Seasons | Reset any time with `/bp newseason <id>` (old progress archived) |

---

## Commands

```
/battlepass                          Open the Battle Pass menu (aliases: /bp, /pass)
/bp addxp <player> <amount>          Admin: give Battle Pass XP
/bp setpremium <player> <true|false> Admin: grant/revoke premium for a player
/bp newseason <id>                   Admin: start a fresh season with a new id
/bp booster global <multiplier> <amount> <unit>          Admin: server-wide XP booster
/bp booster give <player> <multiplier> <amount> <unit>   Admin: personal XP booster
/bp booster clear <global|player>                        Admin: end a booster
```

`/bp open [player]` opens the menu for somebody else (see
[Opening Menus for Other Players](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions#opening-menus-for-other-players-npc-support)).

---

## XP Boosters

A booster multiplies every Battle Pass XP gain a player makes, whatever its source. There are two
kinds and they stack:

| Booster | Set with | Applies to |
|---------|----------|------------|
| **Global** | `/bp booster global 2 1 HOURS` | Everyone online |
| **Personal** | `/bp booster give Steve 1.5 30 MINUTES` | One player |

The effective multiplier is *global × personal*, capped by `boosters.max-multiplier` in
`battlepass.yml` (`5.0` by default). Time units are `SECONDS`, `MINUTES`, `HOURS`, `DAYS`. The
player is told with the `booster-set` / `booster-given` messages, and the info icon of the menu
shows the active booster (`%booster%`).

Boosters are held **in memory** - they end when the server restarts. `/bp booster clear global`
ends the global one early, `/bp booster clear <player>` a personal one.

---

## The Battle Pass Menu

`/battlepass` opens a fully configurable, paginated menu titled **Battle Pass (Rewards)**. The **free track** renders across one row of slots and the **premium track** across a parallel row below it, so each tier shows both rewards side by side. Between them a **dynamic progress bar** fills green as the player advances and turns red at their current level. A central info icon shows the player's tier, total XP, XP to the next tier and premium status.

Every tier tile shares one consistent look, driven by the `gui.tier-item` template: a `Level X (state)` name, a short status description, an **Information** line with the reward **Type** (Free/Premium), and a **Rewards** list built automatically from that tier's reward messages. (Remove the `gui.tier-item` block to fall back to each tier's own `display` name/lore.)

Each tier reward shows one of four states, controlled by `gui.status` in `battlepass.yml` — each state has a short `label` (shown in the tile name), a `description` line, and an optional `material` (the tile icon for that state):

| State | Label | Default icon | Meaning |
|-------|-------|--------------|---------|
| Claimed | `(Claimed)` | Minecart | Already claimed |
| Claimable | `(Unlocked)` | Minecart with Chest | Reached and ready — click to claim |
| Locked | `(Locked)` | Minecart with Chest | Tier not reached yet |
| Premium locked | `(Premium)` | Minecart with Chest | Premium-track reward, premium not unlocked |

**State-based icons:** by default an unclaimed reward shows a **Minecart with Chest** and a claimed reward shows an **empty Minecart**, so progress reads at a glance. Set `material:` under any `gui.status.<state>` entry to change that state's icon, or remove it to fall back to each tier's own `display.material` artwork.

The progress-bar colours are configurable under `gui.progress` (`reached` / `current` / `locked`).

**Per-page titles.** The window title is built once, when the inventory is created, so it cannot normally follow the page a player is on. Set `gui.title-per-page: true` and the menu re-opens on a page turn, which lets `gui.title` use `%first_tier%`, `%last_tier%`, `%page%` and `%pages%` alongside `%season%`:

```yaml
gui:
  title: "<gradient:#ff512f:#dd2476><bold>Battle Pass</bold></gradient> <dark_gray>| <white>Tier %first_tier%-%last_tier%"
  title-per-page: true
```

It defaults to `false`, which keeps the single fixed title and no re-open.

---

## Creating Unlimited Tiers

There is **no cap** on the number of tiers. To add more:

1. Set `max-tier` to however high you want (e.g. `100`).
2. The XP needed for each tier is generated automatically from the `xp.base` and `xp.increment` curve, so every tier always has a requirement — even ones you don't list.
3. Add a `tiers.<number>` entry for any tier you want to grant a reward. A tier may have a `free` track, a `premium` track, or both. Tiers without an entry simply require XP but grant nothing (useful as filler between reward tiers).

```yaml
max-tier: 100
xp:
  base: 1000
  increment: 500
  overrides:        # optional: hand-tune specific tiers
    100: 250000

tiers:
  42:
    free:
      display:
        material: DIAMOND
        name: "<white>Tier 42"
        lore:
          - "<gray>Reward: <green>$1,000,000"
          - ""
          - "%status%"
      rewards:
        commands:
          - "money give %player% 1000000"
        messages:
          - "<green>+ $1,000,000"
        sound: UI_TOAST_CHALLENGE_COMPLETE
    premium:
      display: { material: BEACON, name: "<light_purple>Tier 42 Premium", lore: ["<gray>Reward: <green>100 Gems", "", "%status%"] }
      rewards:
        commands: ["gems give %player% 100"]
        messages: ["<green>+ 100 Gems"]
```

> **Note:** With the default `gui.tier-item` template active, each tile's **name and lore come from that template**, so per-tier `display.name`/`display.lore` (such as the `%status%` line above) are ignored — only the tier's `material` (the tile icon) and its `rewards` matter. The **Rewards** listed in the tooltip are built automatically from each track's `messages`.

Every reward is a **reward bundle** — an unlimited list of `commands` (with `%player%`), an unlimited list of `messages`, and an optional `sound`. Run any command your server has (give currency, crate keys, items, ranks, broadcasts…).

---

## Premium Track

A player is treated as premium if **either**:

- they have the `xprison.battlepass.premium` permission (set `premium.permission` in the config), or
- they were granted premium directly with `/bp setpremium <player> true` (stored per season).

This makes premium easy to sell on your store (give the permission or run the command on purchase) without any pay-to-win, since the free track stays meaningful.

---

## Seasons

The active season is defined under `season:` in `battlepass.yml` (`id`, `display-name`, optional `start-date` / `end-date`). Starting a new season with `/bp newseason <id>` (or changing the id and reloading) gives everyone a clean slate; the previous season's rows stay in the database as an archive.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.battlepass.admin` | Use the `/bp` admin subcommands |
| `xprison.battlepass.premium` | Treats the player as premium (configurable key) |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_battlepass_tier%` | Current tier |
| `%xprison_battlepass_max_tier%` | Highest tier this season |
| `%xprison_battlepass_xp%` | Total season XP |
| `%xprison_battlepass_xp_next%` | XP remaining until the next tier |
| `%xprison_battlepass_premium%` | `Yes` / `No` |
| `%xprison_battlepass_season%` | Current season display name |
| `%xprison_battlepass_booster%` | Effective XP booster (global × personal) |
| `%xprison_battlepass_booster_time%` | Time left on the booster, empty when none is running |

---

## Titles & Sounds

Key moments fire a configurable on-screen **title** and a **sound**, configured under `effects:` in `battlepass.yml`. Each block has an optional `title` (with `enabled`, `title`, `subtitle` and `fade-in`/`stay`/`fade-out` in seconds) and an optional `sound` (with `enabled`, `sound`, `volume`, `pitch`). Set either `enabled: false` to silence just that part — everything ships on by default.

| Event | Title | Sound | Placeholders |
|-------|-------|-------|--------------|
| `tier-up` | ✔ | ✔ | `%tier%`, `%season%` |
| `claim` | – | ✔ | `%tier%` |

```yaml
effects:
  tier-up:
    title:
      enabled: true
      title: "<gradient:#00c6ff:#0072ff><bold>TIER %tier%</bold></gradient>"
      subtitle: "<white>Open <yellow>/bp <white>to claim your rewards"
      fade-in: 1
      stay: 3
      fade-out: 1
    sound:
      enabled: true
      sound: UI_TOAST_CHALLENGE_COMPLETE
      volume: 1.0
      pitch: 1.0
  claim:
    sound:
      enabled: true
      sound: ENTITY_PLAYER_LEVELUP
```

Sound names are standard Bukkit/[XSound](https://github.com/CryptoMorin/XSeries/wiki/XSound) names.

---

## How the Engagement Loop Fits Together

The Battle Pass is the seasonal meta that ties the engagement modules together: [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards) and [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests) both grant Battle Pass XP, so logging in and completing goals feeds tier progression, and the monthly season reset keeps players coming back.

---

## Related Pages

- [battlepass.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/battlepass.yml)
- [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests)
- [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
- [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API)
