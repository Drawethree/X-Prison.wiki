# Coinflip Addon

The Coinflip addon is an optional premium add-on for X-Prison that gives players an open wager lobby where they can post coinflip challenges for any registered currency, challenge specific players directly, and view their full win/loss history — all through a GUI with no command arguments required.

---

## Table of Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Commands & Permissions](#commands--permissions)
5. [GUI Walkthrough](#gui-walkthrough)
6. [Direct Challenges](#direct-challenges)
7. [House Cut](#house-cut)
8. [Challenge Expiry & Crash Recovery](#challenge-expiry--crash-recovery)
9. [Statistics & Leaderboard](#statistics--leaderboard)
10. [Developer API Events](#developer-api-events)
11. [Messages](#messages)
12. [Troubleshooting](#troubleshooting)

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | `2026.2.2.5` or newer |
| **Java 17+** | Required |
| **Paper / Spigot / Folia** | 1.13 – latest |

---

## Installation

1. Download `X-Prison-Coinflip-*.jar` from your purchase platform.
2. Place the JAR inside `plugins/X-Prison/addons/`.
3. Restart the server (do not use `/reload`).
4. The addon generates its config at `plugins/X-Prison/addons/X-Prison-Coinflip/coinflip.yml` and its messages at `coinflip-messages.yml`.
5. Edit the config as needed and run `/coinflip reload` to apply changes without restarting.

---

## Configuration

The addon generates its config at `plugins/X-Prison/addons/X-Prison-Coinflip/coinflip.yml`. New keys added in updates are merged in automatically — your own values are never overwritten.

```yaml
enabled: true

command:
  name: coinflip
  aliases:
    - cf

# House cut applied to the pot (0.0 = no cut, 0.05 = 5%)
house-cut: 0.0

# Seconds before an unaccepted challenge expires and the wager is refunded
challenge-expiry-seconds: 60

# Wager limits
min-wager: 100.0
max-wager: 1000000000.0

# Which currencies are allowed. Use ["all"] to allow every registered currency,
# or list specific currency names, e.g. ["money", "tokens"]
allowed-currencies:
  - all

# Preset wager amount buttons shown in the configure GUI
preset-amounts:
  - 1000.0
  - 10000.0
  - 100000.0
  - 1000000.0
  - 10000000.0
  - 100000000.0

sounds:
  challenge-created: ENTITY_ARROW_HIT_PLAYER
  challenge-accepted: ENTITY_PLAYER_LEVELUP
  win: ENTITY_VILLAGER_YES
  lose: ENTITY_VILLAGER_NO
  flip-tick: BLOCK_NOTE_BLOCK_PLING

gui:
  lobby:
    title: "&6&lCoinflip &8- &7Open Challenges"
    rows: 6
    challenge-item:
      material: PLAYER_HEAD
      name: "&e%player%'s Challenge"
      lore:
        - "&7Currency: &e%currency%"
        - "&7Wager:    &e%amount%"
        - ""
        - "&aClick to join!"
      custom-model-data: 0
    direct-challenge-item:
      material: PLAYER_HEAD
      name: "&d%player%'s Challenge &8(Direct)"
      lore:
        - "&7Currency: &e%currency%"
        - "&7Wager:    &e%amount%"
        - ""
        - "&dThis challenge is for you only!"
        - "&aClick to accept!"
      custom-model-data: 0
    create-item:
      material: LIME_CONCRETE
      name: "&a&lCreate Challenge"
      lore:
        - "&7Post a new public coinflip challenge"
        - "&7or use &e/coinflip challenge <player>"
        - "&7to challenge someone directly."
      slot: 49
      custom-model-data: 0
    own-challenge-item:
      material: ORANGE_CONCRETE
      name: "&6Your Active Challenge"
      lore:
        - "&7Currency: &e%currency%"
        - "&7Wager:    &e%amount%"
        - ""
        - "&cRight-click to cancel"
      slot: 48
      custom-model-data: 0
    filler:
      material: GRAY_STAINED_GLASS_PANE
      name: " "
    prev-page-slot: 45
    next-page-slot: 53

  configure:
    title: "&6&lCoinflip &8- &7Create Challenge"
    rows: 5
    currency-row-start: 9
    amount-row-start: 27
    confirm-slot: 44
    cancel-slot: 36
    custom-amount-slot: 35
    filler:
      material: GRAY_STAINED_GLASS_PANE
      name: " "
    confirm-item:
      material: LIME_CONCRETE
      name: "&a&lPost Challenge"
      lore:
        - "&7Currency: &e%currency%"
        - "&7Wager:    &e%amount%"
        - ""
        - "&aClick to post!"
      custom-model-data: 0
    cancel-item:
      material: RED_CONCRETE
      name: "&c&lCancel"
      lore: []
      custom-model-data: 0
    custom-amount-item:
      material: OAK_SIGN
      name: "&e&lCustom Amount..."
      lore:
        - "&7Click to type a custom amount in chat"
      custom-model-data: 0

  confirm-join:
    title: "&6&lCoinflip &8- &7Join Challenge"
    rows: 3
    accept-item:
      material: LIME_CONCRETE
      name: "&a&lAccept &8- &7Match Wager"
      lore:
        - "&7Wager: &e%amount% %currency%"
        - ""
        - "&aClick to flip the coin!"
      custom-model-data: 0
    back-item:
      material: ARROW
      name: "&7&lBack"
      lore: []
      custom-model-data: 0

  result:
    title: "&6&lCoinflip &8- &7Result"
    rows: 3
    animation-ticks: 70
    auto-close-ticks: 100
    winner-item:
      material: PLAYER_HEAD
      name: "&6&l%player% WINS!"
      lore:
        - "&7Currency: &e%currency%"
        - "&aPot:  +%pot%"
        - "&7Cut:   %tax%%"
      custom-model-data: 0
    close-item:
      material: BARRIER
      name: "&cClose"
      lore: []
      custom-model-data: 0
```

### Key options

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Master switch — set `false` to disable the addon without uninstalling it |
| `house-cut` | `0.0` | Fraction of the pot taken as a server fee. `0.05` = 5 %. Burned from the economy (not redistributed) |
| `challenge-expiry-seconds` | `60` | How long a posted challenge stays open before being auto-cancelled and the wager refunded |
| `min-wager` / `max-wager` | `100` / `1 000 000 000` | Wager amount bounds. Players cannot post or accept challenges outside this range |
| `allowed-currencies` | `["all"]` | List of internal currency names to allow. Use `["all"]` to allow every registered currency |
| `preset-amounts` | six values | Buttons shown in the Create Challenge GUI. Can be any number of entries |
| `sounds.*` | various | Bukkit Sound enum names. Set a value to `""` or `BLOCK_AIR` to silence that event |
| `gui.result.animation-ticks` | `70` | Duration of the coin-flip animation in ticks (20 ticks = 1 second) |
| `gui.result.auto-close-ticks` | `100` | Ticks after the animation before the result GUI closes automatically |

---

## Commands & Permissions

The main command is `/coinflip` (alias: `/cf`).

| Command | Permission | Description |
|---|---|---|
| `/coinflip` | `xprison.coinflip.use` | Open the coinflip lobby |
| `/coinflip challenge <player>` | `xprison.coinflip.use` | Challenge a specific player directly |
| `/coinflip stats [player]` | `xprison.coinflip.use` | View coinflip stats for yourself or another player |
| `/coinflip top [currency]` | `xprison.coinflip.use` | View the top 10 players by net profit |
| `/coinflip help` | `xprison.coinflip.use` | Show command help |
| `/coinflip reload` | `xprison.coinflip.admin` | Reload config and messages |

Both permissions default to **op**. Grant `xprison.coinflip.use` to let regular players use the feature.

---

## GUI Walkthrough

### 1 — Lobby

Opened with `/coinflip`. Shows all active public challenges as paginated player-head items. If you have been sent a direct challenge it appears highlighted in a different colour and is only visible to you.

- **Create Challenge** (bottom-center) — opens the Configure GUI
- **Your Active Challenge** (bottom-left, when you have one) — left-click to view, right-click to cancel and get your wager refunded
- Arrow items at the bottom-left / bottom-right corners page through challenges

### 2 — Configure

Opened from the lobby Create button or from `/coinflip challenge <player>`.

- **Row 2** — click a currency icon to select which currency to wager
- **Row 4** — click a preset amount or the **Custom Amount** button to type an amount in chat
- **Post Challenge** (bottom-right) — deducts the wager from your balance and posts the challenge to the lobby
- **Cancel** (bottom-left) — closes without posting; no currency is taken

### 3 — Confirm Join

Opened by clicking any challenge in the lobby. Shows the challenger's player head, their wager amount, and the currency.

- **Accept** — matches the wager (deducted immediately) and resolves the flip
- **Back** — returns to the lobby without spending anything

### 4 — Result

Shown to both participants after a flip is resolved.

- An animated coin (alternating player heads) spins in the center slot while the border flashes
- After the animation, the winner's head is revealed and the border turns green (if you won) or red (if you lost)
- The item lore shows the full pot, the house cut percentage, and the amount burned
- The GUI closes automatically after `auto-close-ticks` ticks, or immediately when clicking the **Close** barrier item

---

## Direct Challenges

Run `/coinflip challenge <player>` (or open the Configure GUI while the target is already known) to challenge a specific online player.

- The target receives a chat notification and a clickable `/coinflip` link
- In the lobby the challenge is shown in a distinct colour and is **only visible to the target player**
- No one else can accept or see a direct challenge
- The challenger can still cancel by right-clicking the orange **Your Active Challenge** button in the lobby
- Direct challenges expire on the same timer as public ones

---

## House Cut

Set `house-cut` to a decimal fraction (e.g. `0.05` for 5 %). When a flip resolves:

1. The pot is calculated as `wager × 2`
2. `pot × house-cut` is calculated as the cut and **burned** (removed from the economy — not added to any account)
3. The winner receives `pot - cut`

A house cut of `0.0` (the default) means the full pot goes to the winner.

---

## Challenge Expiry & Crash Recovery

**Expiry** — every challenge is scheduled to expire after `challenge-expiry-seconds`. If no one accepts it in time, the wager is refunded to the challenger and the challenge is removed from the lobby.

**Crash recovery** — wagers are written to the database *before* they are deducted from the player's balance. On the next server start after a crash:

- Challenges that expired during downtime are detected and the wager is automatically refunded
- Challenges still within their expiry window are re-registered and continue counting down from when the server restarted
- The startup log reports how many challenges were recovered and how many were refunded:
  ```
  [Coinflip] Restored 3 challenge(s) from last session.
  [Coinflip] Refunded 1 challenge(s) that expired during downtime.
  ```

On a **clean shutdown**, all pending challenges are refunded before the server stops.

---

## Statistics & Leaderboard

### `/coinflip stats [player]`

Displays wins, losses, and net profit per currency. If `[player]` is omitted, shows your own stats.

```
[Coinflip] Coinflip Stats - Steve
  tokens:
    Wins:   42
    Losses: 38
    Net (tokens): 1250000
```

Net profit is calculated as the sum of `(pot × (1 - house_cut) - wager)` for each win and `(-wager)` for each loss.

### `/coinflip top [currency]`

Shows the top 10 players by net profit for the specified currency. If `[currency]` is omitted, it defaults to the first available currency.

---

## Developer API Events

The addon fires the following Bukkit events. All events are on the main thread. Cancellable events stop the action when `setCancelled(true)` is called.

| Event | Cancellable | Fired when |
|---|---|---|
| `CoinflipCreateEvent` | Yes | A player posts a new challenge (public or direct). Cancelling prevents the challenge from being created and refunds the wager. |
| `CoinflipAcceptEvent` | Yes | A player attempts to accept a challenge. Cancelling prevents the flip from happening and refunds the accepter's wager. |
| `CoinflipResolveEvent` | No | A flip has been resolved and a winner determined. Contains both players, the winner UUID, the pot, and the house cut. |
| `CoinflipCancelEvent` | No | A challenge is cancelled by the challenger. Contains the refunded wager amount. |
| `CoinflipExpireEvent` | No | A challenge expires without being accepted. Contains the refunded wager amount. |

---

## Messages

All player-facing messages are in `plugins/X-Prison/addons/X-Prison-Coinflip/coinflip-messages.yml`. Run `/coinflip reload` after editing. Supports legacy `&` colour codes.

```yaml
prefix: "&8[&6Coinflip&8] &r"

messages:
  no_permission:                  "&cYou don't have permission."
  module_disabled:                "&cCoinflip is currently disabled."
  players_only:                   "&cThis command can only be used by players."

  already_have_challenge:         "&cYou already have an active challenge. Cancel it first."
  challenge_not_found:            "&cThat challenge no longer exists."
  self_join:                      "&cYou cannot join your own challenge."
  challenge_self:                 "&cYou cannot challenge yourself."
  challenge_target_only:          "&cThis challenge is for &e%player% &conly."
  not_enough_funds:               "&cYou don't have enough &e%currency%&c. Required: &e%amount%&c."
  below_min_wager:                "&cMinimum wager is &e%min%&c."
  above_max_wager:                "&cMaximum wager is &e%max%&c."
  currency_not_allowed:           "&cThat currency is not allowed for coinflip."

  challenge_created:              "&aYour coinflip challenge has been posted! Wager: &e%amount% %currency%&a."
  direct_challenge_created:       "&aChallenge sent to &e%player%&a! Wager: &e%amount% %currency%&a."
  direct_challenge_received:      "&6%player% &echallenges you to a coinflip! Wager: &a%amount% %currency%&e. Open &a/coinflip &eto accept."
  challenge_cancelled:            "&aCoinflip challenge cancelled. &e%amount% %currency% &arefunded."
  challenge_expired:              "&cYour coinflip challenge expired. &e%amount% %currency% &crefunded."

  won:                            "&6&lYOU WON! &aYou won &e%pot% %currency% &afrom &e%opponent%&a!"
  lost:                           "&c&lYOU LOST! &cYou lost &e%wager% %currency% &cto &e%opponent%&c."
  tax_info:                       "&7(House cut: &e%tax%%&7 — &e%cut_amount% %currency%&7 burned)"

  custom_amount_prompt:           "&eType a wager amount in chat, or type &ccancel &eto abort:"
  custom_amount_invalid:          "&cInvalid amount. Enter a positive number."
  custom_amount_cancelled:        "&eCoinflip amount entry cancelled."

  stats_header:                   "&6&lCoinflip Stats &8- &e%player%"
  stats_wins:                     "&7Wins:   &a%wins%"
  stats_losses:                   "&7Losses: &c%losses%"
  stats_net:                      "&7Net (%currency%): &e%net%"

  top_header:                     "&6&lCoinflip Top &8(&e%currency%&8)"
  top_entry:                      "&8%rank%. &e%player%: &a%net%"
  top_no_data:                    "&7No data yet for this currency."

  reload_complete:                "&aCoinflip reloaded."
```

---

## Troubleshooting

**"Coinflip is currently disabled" on every command**
- Check `enabled: true` is set in `coinflip.yml`.
- Check the server console for errors during addon startup — a missing Currency module or database connection failure will disable the addon.

**Players can't find the command**
- Confirm `xprison.coinflip.use` has been granted to the relevant group.
- If you changed the command name or alias in config, run `/coinflip reload` and then restart the server (command registration is done at startup).

**Challenge disappears before it can be accepted**
- Increase `challenge-expiry-seconds` in the config. The default is 60 seconds.

**House cut not applying**
- `house-cut` must be a decimal fraction, not a percentage. Use `0.05` for 5 %, not `5`.

**Wagers lost after a crash / unexpected shutdown**
- Wagers are written to the database before they are deducted. Run the server normally and the startup recovery logic will automatically refund any challenges that expired during downtime.

**Stats showing 0 for a player who has flipped**
- Statistics are read from the history table. If the player's flips happened before the addon was first installed (no history rows), stats will show 0. This corrects itself as new flips are recorded.

**"Unknown currency" error**
- Make sure `allowed-currencies` contains the exact internal currency name as defined in `currencies.yml` (case-sensitive). Use `["all"]` to allow every registered currency without listing them manually.
