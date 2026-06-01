# Coinflip Addon

The Coinflip addon is an optional premium add-on for X-Prison that lets players wager any registered currency in a public coinflip lobby. Challenges are open — any player can post a wager and any other player can accept it. The entire flow is GUI-driven with no command arguments required for normal gameplay.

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
4. Default config files are created at `plugins/X-Prison/addons/Coinflip/`.
5. Edit `coinflip.yml` and `coinflip-messages.yml` as needed.
6. Run `/coinflip reload` to apply changes without restarting.

---

## How It Works

1. **Post a challenge** — Player runs `/coinflip`, clicks **Create Challenge**, picks a currency and wager amount, and confirms. Their wager is immediately escrowed and the challenge appears in the lobby for everyone to see.
2. **Join a challenge** — Any other player opens `/coinflip`, clicks an open challenge, and clicks **Accept**. Both wagers are locked in and the coin is flipped instantly.
3. **Result** — The winner receives the full pot minus the house cut (if configured). A result screen is shown to both players.

Challenges that nobody accepts expire after a configurable timeout and the original wager is refunded automatically.

### Crash safety

Challenge data is written to the database **before** the wager is deducted. If the server crashes while a challenge is open, the wager is automatically refunded to the challenger on the next startup — no money is ever lost.

---

## Commands & Permissions

| Command | Permission | Default | Description |
|---|---|---|---|
| `/coinflip` | `xprison.coinflip.use` | All players | Open the coinflip lobby |
| `/coinflip help` | `xprison.coinflip.use` | All players | Show command help |
| `/coinflip stats [player]` | `xprison.coinflip.use` | All players | View coinflip statistics |
| `/coinflip top [currency]` | `xprison.coinflip.use` | All players | Top players by net profit |
| `/coinflip reload` | `xprison.coinflip.admin` | Operators | Reload config and messages |

**Aliases:** `/cf`

---

## Configuration

The main config is at `plugins/X-Prison/addons/Coinflip/coinflip.yml`.

```yaml
enabled: true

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
  win: UI_TOAST_CHALLENGE_COMPLETE
  lose: ENTITY_VILLAGER_NO
  flip-tick: BLOCK_NOTE_BLOCK_PLING
```

### Key options

| Option | Description |
|---|---|
| `enabled` | Master switch. Set to `false` to disable all coinflip functionality |
| `house-cut` | Fraction of the pot kept as a house fee (`0.0`–`1.0`). `0.05` = 5%. The cut is burned from the economy |
| `challenge-expiry-seconds` | How long a posted challenge stays open before auto-expiring and refunding the challenger |
| `min-wager` / `max-wager` | Minimum and maximum wager any player can post |
| `allowed-currencies` | List of internal currency names allowed for coinflip, or `["all"]` for no restriction |
| `preset-amounts` | List of preset buttons shown in the "Create Challenge" GUI. Players can also type a custom amount |
| `sounds.*` | Bukkit Sound enum names played at each moment in the flip. Leave blank to disable a sound |

### GUI configuration

All GUI titles, item names, lore, materials, and slot positions are configurable under the `gui:` block in `coinflip.yml`. The four GUIs are:

| GUI | YAML key | Purpose |
|---|---|---|
| Lobby | `gui.lobby` | Shows all open challenges and a Create button |
| Configure | `gui.configure` | Choose currency, wager amount, and confirm |
| Confirm Join | `gui.confirm-join` | Review the challenge and accept or go back |
| Result | `gui.result` | Post-flip animation and outcome screen |

---

## Messages

All player-facing text is in `plugins/X-Prison/addons/Coinflip/coinflip-messages.yml`. Run `/coinflip reload` after editing. Both `&` colour codes and MiniMessage tags are supported.

```yaml
messages:
  no_permission:            "&cYou don't have permission."
  module_disabled:          "&cCoinflip is currently disabled."
  already_have_challenge:   "&cYou already have an active challenge. Cancel it first."
  challenge_not_found:      "&cThat challenge no longer exists."
  self_join:                "&cYou cannot join your own challenge."
  not_enough_funds:         "&cYou don't have enough &e%currency%&c. Required: &e%amount%&c."
  below_min_wager:          "&cMinimum wager is &e%min%&c."
  above_max_wager:          "&cMaximum wager is &e%max%&c."
  currency_not_allowed:     "&cThat currency is not allowed for coinflip."
  challenge_created:        "&aYour coinflip challenge has been posted! Wager: &e%amount% %currency%&a."
  challenge_cancelled:      "&aCoinflip challenge cancelled. &e%amount% %currency% &arefunded."
  challenge_expired:        "&cYour coinflip challenge expired. &e%amount% %currency% &crefunded."
  won:                      "&6&lYOU WON! &aYou won &e%pot% %currency% &afrom &e%opponent%&a!"
  lost:                     "&c&lYOU LOST! &cYou lost &e%wager% %currency% &cto &e%opponent%&c."
  tax_info:                 "&7(House cut: &e%tax%%&7 — &e%cut_amount% %currency%&7 burned)"
  custom_amount_prompt:     "&eType a wager amount or &ccancel &eto abort:"
  # ... (see full file for all keys)
```

---

## Statistics

Each completed coinflip is recorded in the database. Players can view their own stats or look up another player:

```
/coinflip stats           — your own stats
/coinflip stats Steve     — Steve's stats
```

**Output includes:** total wins, total losses, and net profit per currency (only currencies with activity are shown).

### Leaderboard

```
/coinflip top             — top 10 by net profit (first registered currency)
/coinflip top tokens      — top 10 by net profit for the "tokens" currency
```

---

## Custom Events (for Developers)

The Coinflip addon exposes Bukkit events in the package `dev.drawethree.xprison.coinflip.api.event`. Other plugins can listen to these to integrate with the coinflip system:

| Event | Cancellable | When fired |
|---|---|---|
| `CoinflipCreateEvent` | ✅ Yes | Before a challenge is posted and the wager is escrowed. Cancel to block the challenge |
| `CoinflipAcceptEvent` | ✅ Yes | Before the accepter's wager is escrowed. Cancel to reject the acceptance |
| `CoinflipResolveEvent` | ❌ No | After the coin is flipped and the winner is paid |
| `CoinflipExpireEvent` | ❌ No | When a challenge expires (timeout or challenger disconnects) |
| `CoinflipCancelEvent` | ❌ No | When the challenger manually cancels their challenge |

All events extend `CoinflipEvent`, which exposes `getChallenge()` returning the `CoinflipChallenge` model (challenger UUID, currency, wager, state).

`CoinflipResolveEvent` additionally exposes `getWinner()`, `getLoser()`, `getPot()`, and `getHouseCutAmount()`.

To depend on the Coinflip addon in your own plugin, add the JAR as a `provided` dependency in your build — the classes are available at runtime through X-Prison's classloader.

---

## Troubleshooting

**Challenge won't post / "database error" in console**
- Check your database configuration in X-Prison's `config.yml`. The coinflip tables are created in the same database X-Prison uses.
- Restart the server if the error persists after fixing the database config.

**Wager not refunded after server restart**
- This should happen automatically. Check the server startup log for `[Coinflip] Recovered N pending challenge(s) — funds refunded.`
- If it does not appear, check for errors earlier in the log during addon enable.

**Currency not appearing in the Create Challenge GUI**
- Verify the currency is registered in `currencies.yml` and `enabled: true`.
- If you're using `allowed-currencies`, make sure the currency's internal name (lowercase) is in the list, or set it to `["all"]`.

**Players can post wagers above the server's max balance**
- Set `max-wager` in `coinflip.yml` to match your economy's practical ceiling.

**Custom amount input not working**
- The player must have chat access. If a chat-management plugin is cancelling all chat events at a high priority, the custom amount prompt will not receive the player's response.

**`/coinflip reload` doesn't take effect for active challenges**
- Reload only updates config values and messages. Challenges already in progress use the settings they were created with and are not affected by a reload.
