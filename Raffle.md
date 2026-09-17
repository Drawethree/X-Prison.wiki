# Raffle

**Raffle** is a premium addon: timed ticket raffles with a shared pool, one random winner per round,
a schedule that follows your server's day, IP-aware purchase limits, a browsable winners history,
server-wide winner titles and a built-in currency sink — the winner takes their share and the rest of
the pool is destroyed.

> Requires X-Prison `2026.3.10.2+` with the **Currency** module. Drop `X-Prison-Raffle-1.0.0.jar`
> into `plugins/X-Prison/addons/` and restart. PlaceholderAPI is optional.

---

## How it works

1. A round opens and is announced to everyone. Its length is decided by the local time it starts at
   (`schedule.bands`): out of the box **1h from 15:00, 2h from 19:00 and 3h from 23:00**, read in
   the time zone set by `time.timezone` in X-Prison's [config.yml](config.yml). Bands wrap around
   midnight, so the last band applies until the first.
2. Players buy tickets from `/raffle` or with `/raffle buy <amount>`. Every ticket is one entry.
3. Reminders are broadcast at the configured marks before the draw (`10m`, `5m`, `1m`).
4. When every ticket is sold, entries close ("Sold out") but the draw still happens on schedule.
5. When the timer ends the round is drawn — unless fewer than `quiet-rounds.minimum-tickets` were
   sold. Then it is **extended** by `extend-by`, announced, up to `max-extensions` times, and drawn
   with whatever was sold after that.
6. One ticket is drawn at random. Its owner instantly receives `winner-share-percent` of the pool,
   gets a personal title and message, and everyone online sees the winner broadcast and title. The
   remainder of the pool is destroyed.
7. After `break-between-rounds` the next round opens.

A round with no tickets closes without a winner. A round that ended while the server was down is
drawn on the next start with whatever was sold. A prize that could not be paid (for example the
currency was missing) is paid on the next start.

---

## Files

Written to `plugins/X-Prison/addons/Raffle/` on first start. Files are only written when missing, so
your edits are never overwritten; a setting added by an update falls back to the bundled default and
is named once in the console.

| File | Holds |
|---|---|
| `raffle.yml` | Switch, currency, command labels, permissions, ticket price / capacity / winner share, limits, schedule, quiet rounds, reminders, history size, every announcement, the winner's personal effect and small sound cues. |
| `raffle-gui.yml` | The main menu, the winners menu and the purchase confirmation. |
| `raffle-messages.yml` | Every chat line. All MiniMessage (legacy `&` codes work too). |

### Currency

```yaml
currency: credits
```

The internal name of an X-Prison currency. X-Prison `2026.3.10.2` ships `credits` as a default
currency on fresh installs; a server upgraded from an older version has to paste the `credits:`
block from [currencies.yml](currencies.yml) (the config updater never touches the currency list) or
point this at `tokens`, `money`, `gems` or any currency it already has. While the currency does not
exist the console says so at startup, nobody can buy a ticket and no round opens; fix it and run
`/raffle reload`.

### Tickets and limits

```yaml
tickets:
  price: 10
  capacity: 5000
  winner-share-percent: 70
limits:
  max-per-person: 500
  count-alts-by-ip: true
  confirm-from: 100
```

- `price`, `capacity` and `winner-share-percent` are copied into a round when it opens, so a reload
  never changes a live round's money. `max-per-person` is read live.
- `count-alts-by-ip: true` counts every account that bought from the same connection this round
  against one shared `max-per-person`. `xprison.raffle.bypass.alts` counts a player on their own
  account only; `xprison.raffle.bypass.limit` ignores the personal cap (capacity still applies).
- Purchases of `confirm-from` tickets or more open a confirmation menu. Shift-click ("buy the
  maximum") always asks.

### Schedule

```yaml
schedule:
  break-between-rounds: 5m
  fallback-duration: 1h
  bands:
    - from: '15:00'
      duration: 1h
    - from: '19:00'
      duration: 2h
    - from: '23:00'
      duration: 3h
```

A round's length is the `duration` of the band whose `from` is the latest one at or before the local
time the round starts. Durations are elapsed time, so daylight-saving changes never stretch a round.
With an empty list every round lasts `fallback-duration`.

> The "Rounds run 1h from 15:00 ..." line of the info item in `raffle-gui.yml` is plain lore (its
> `%timezone%` shows the global zone). Update it
> when you change the bands.

### Quiet rounds and reminders

```yaml
quiet-rounds:
  minimum-tickets: 100
  extend-by: 30m
  max-extensions: 4
reminders:
  remind-at: [10m, 5m, 1m]
```

Times accept `30s`, `5m`, `1h30m`, `1d`. A reminder longer than the round (or the extension) it
belongs to is skipped rather than fired the moment the round opens.

### Announcements

Every key under `announcements:` (`round-open`, `reminder`, `extension`, `sold-out`, `winner`,
`no-winner`, `cancelled`) has the same shape:

```yaml
winner:
  enabled: true
  broadcast: "<gold><bold>RAFFLE</bold> <yellow>%winner% <gray>won <green>%prize% %currency% ..."
  title:
    enabled: true
    title: "<gold><bold>RAFFLE WINNER</bold>"
    subtitle: "<yellow>%winner% <gray>won <green>%prize% %currency%"
    fade-in: 1
    stay: 4
    fade-out: 1
  sound:
    enabled: true
    sound: ENTITY_PLAYER_LEVELUP
    volume: 1.0
    pitch: 1.0
```

Broadcasts go to every online player with the message prefix. Sounds accept both `ENTITY_PLAYER_LEVELUP`
and `entity.player.levelup`; an unknown name is logged once and silenced. `winner-personal` is the
title and sound the winner alone receives, and `effects.purchase` / `denied` / `menu-open` are the
small cues for the acting player.

Placeholders: `%round% %pool% %prize% %sold% %capacity% %remaining% %time-left% %next-opens-in%
%duration% %price% %currency% %extend-by% %extensions% %max-extensions%`, plus `%winner% %tickets%
%total-tickets% %chance%` for the winner.

---

## Menus

`raffle-gui.yml` ships the reference layout: a 3-row menu with grey glass filler, the rules paper in
slot 0, the buy emerald in slot 11, the live current-raffle ender chest in slot 13 (replaced by
`no-round` between rounds), the winners clock in slot 15 and a close barrier in slot 22.

- Items accept `material`, `name`, `lore`, `custom_model_data`, `glow` and `head-texture` (base64).
  Any menu accepts a `decorations:` block of extra non-clickable items.
- `menu.refresh-seconds` is how often the countdown redraws (`0` disables live refresh).
- `buy.left-click-amount` / `right-click-amount` and `current.click-amount` set how many tickets a
  click buys.
- `gui.status.*` are the fragments `%status%` shows per state.
- `winners-menu` paginates the history over `content-slots` with player heads; `confirm` is the
  purchase confirmation with a preview item.

Static placeholders work everywhere: `%price% %max-per-person% %capacity% %winner-share% %currency%
%break% %timezone% %minimum-tickets% %extend-by% %max-extensions%`. Round placeholders:
`%round% %status% %pool% %pool_long% %prize% %prize_long% %your-tickets% %chance% %sold% %remaining%
%time-left% %next-opens-in% %extensions% %last-winner% %last-prize%`.

---

## Commands

| Command | Permission | Does |
|---|---|---|
| `/raffle` | `permissions.use` (blank = everyone) | Opens the raffle menu. |
| `/raffle <player>` | `xprison.menu.other` | Opens the menu for another online player. |
| `/raffle buy <amount>` | use | Buys tickets (confirmation from `confirm-from`). |
| `/raffle winners [player]` | use | Opens the winners history. |
| `/raffle help` | use | Lists what the sender may run. |
| `/raffle start` | admin | Opens a round now. |
| `/raffle draw` | admin | Draws the current round now (ignores the quiet minimum). |
| `/raffle cancel` | admin | Cancels the round and refunds every ticket. |
| `/raffle extend <time>` | admin | Pushes the draw back; does not count as a quiet-round extension. |
| `/raffle info` | admin | Round, pool, sales, time left, last winner. |
| `/raffle history [page]` | admin | Winners in chat, 10 per page. |
| `/raffle give <player> <amount>` | admin | Adds free tickets (nothing added to the pool). |
| `/raffle take <player> <amount>` | admin | Removes tickets (no refund). |
| `/raffle reload` | admin | Re-reads all three files. `/xprison reload` and `/xprison reload Raffle` do the same. |

| Permission | Grants |
|---|---|
| `xprison.raffle.admin` | The admin subcommands. |
| `xprison.raffle.bypass.alts` | Own-account counting only. |
| `xprison.raffle.bypass.limit` | No personal cap. |

Labels and permission nodes are configurable (`command.labels`, `permissions.*`).

---

## Placeholders

Requires PlaceholderAPI. Identifier `xprisonraffle`.

| Placeholder | Gives |
|---|---|
| `%xprisonraffle_round%` | Current round number (last round while closed) |
| `%xprisonraffle_status%` / `_status_raw` | Status fragment / `OPEN` `EXTENDED` `SOLD_OUT` `DRAWING` `CLOSED` |
| `%xprisonraffle_pool%` / `_pool_raw` | Pool, formatted / plain |
| `%xprisonraffle_prize%` / `_prize_raw` | Winner's share of the pool |
| `%xprisonraffle_sold%` `_capacity` `_remaining` | Ticket counts |
| `%xprisonraffle_time_left%` `_next_opens_in` | Countdowns |
| `%xprisonraffle_tickets%` `_chance` | The viewer's tickets and win chance |
| `%xprisonraffle_price%` `_max_per_person` `_currency` | Static settings |
| `%xprisonraffle_last_winner%` `_last_prize` `_last_round` | Most recent winner |

---

## Storage

Uses X-Prison's database (H2, SQLite or MySQL): `xprison_raffle_rounds`, `xprison_raffle_tickets`,
`xprison_raffle_winners`. Amounts are stored as text so OP-scale values stay exact. A ticket is
written before the purchase is final and refunded on the spot if the write fails.

---

## Custom Events (for Developers)

Package `dev.drawethree.xprison.raffle.api.event` (inside the addon jar). Every event exposes
`getRound()` — a snapshot of the round.

| Event | Cancellable | Notes |
|---|---|---|
| `RaffleTicketPurchaseEvent` | yes | `getPlayer()`, `getAmount()` / `setAmount(int)`, `getCost()`. A changed amount is re-validated. |
| `RaffleRoundStartEvent` | no | Fired when a round opens. |
| `RaffleDrawEvent` | no | `getWinner()`, `getWinnerName()`, `getPool()`, `getPayout()`, `getWinnerTickets()`, `getTotalTickets()`. |
| `RaffleRoundCancelEvent` | no | `getRefundedPlayers()`, `getRefundedTotal()`. |

```java
@EventHandler
public void onDraw(RaffleDrawEvent event) {
    getLogger().info(event.getWinnerName() + " won " + event.getPayout().toPlainString());
}
```

---

## Troubleshooting

- **"No currency named 'credits' is registered"** — add the currency to `currencies.yml` or change
  `currency:` in `raffle.yml`, then `/raffle reload`.
- **The info item still says "1h from 15:00" after I changed the bands** — that line is plain lore;
  edit it in `raffle-gui.yml`.
- **A reminder never fires** — reminders longer than the round or the extension are skipped on
  purpose.
- **"Unknown sound"** — the name is not in the sound registry; use the enum name or the
  `namespace.key` form.
