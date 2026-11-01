# Coinflip

Players wager any X-Prison currency against each other, head to head. One player puts a coinflip up,
another takes it, and the pot goes to whoever the coin lands on.

Every flip is **provably fair**: the outcome is locked behind a hash before anyone can join, and the
secret behind that hash is revealed afterwards so either player can check the result themselves.

> **Addon** — drop `X-Prison-Coinflip-<version>.jar` into `plugins/X-Prison/addons/` and restart.
> Requires the **Currency** module, and X-Prison `2026.3.15.1` or newer (1.2.0+).

Unlike the [Casino](Casino), which plays against the house and destroys what it wins, Coinflip is
player-versus-player: it moves currency between two players and only ever removes the house cut.

---

## Files

| File | Purpose |
|---|---|
| `Coinflip/coinflip.yml` | Wager limits, the house cut, broadcasts, fairness, self-exclusion |
| `Coinflip/coinflip-gui.yml` | Every menu — slots, items, lore |
| `Coinflip/coinflip-messages.yml` | Every message, raw MiniMessage |

All of it reloads with `/cf reload`.

Your files are never rewritten by an update, so your comments and your edits survive. A message or
setting a later version adds falls back to the copy bundled in the jar, and the console names it once
at startup so you can add and reword it when you want to.

---

## How a flip works

1. A player puts one up with `/cf create <currency> <amount>`. The wager is taken immediately.
2. It appears on the board — `/cf` — for **everyone**. There are no private challenges.
3. Another player clicks it, confirms, and their matching wager is taken.
4. The coin is flipped, the pot is paid to the winner minus the house cut, and both players watch the
   result.

A game has **no expiry**. It stays up until somebody takes it, its owner runs `/cf cancel`, or its
owner disconnects — in which case it is closed quietly and the wager handed straight back. One game
per player at a time.

---

## Provable fairness

Neither player has to trust the server.

When a game is posted the server picks a 256-bit secret and publishes only its **SHA-256 hash**, so
it is committed to an answer before it knows who will join. Both players then contribute a seed of
their own, and the outcome is `HMAC-SHA256(serverSeed, clientSeed)`. An even leading byte is the
player who posted the game, an odd one the player who joined. Once the coin lands, the secret is
revealed.

Each game carries a short id — eight hex characters, like `bd71e2e9` — shown on its head alongside
the full committed hash, so a player can read both before deciding to join.

### Your own seed

```
/cf seed              what you are contributing right now
/cf seed <text>       set your own
/cf seed reset        back to the default
```

A player who has not set one contributes their UUID. The composed client seed is
`<challengerSeed>:<accepterSeed>:<gameId>`, so both sides are in it — though only the joining
player's half is genuinely unpredictable to the server, which committed before it knew who would
join. Including the challenger's means neither player can be told their seed did not count.

Changing a seed cannot be used to fish for a good roll: the roll needs the server seed, and all
anybody has before the flip is a hash of it.

```
/cf verify bd71e2e9
```

prints the hash, the revealed seed, the client seed and the roll, then re-runs the whole calculation
and reports whether it still checks out. Anyone can do that arithmetic themselves and get the same
answer — and because the hash was visible **before** the join, a server that changed its mind
afterwards could not produce a seed that still hashes to it.

`/cf fair` toggles the hash and seed onto every result message, for players who want to see it every
time. The choice is stored, so it survives a relog.

```yaml
fair:
  enabled: true
  retention-days: 7    # how long a flip stays checkable; 0 keeps them forever
```

**Player totals are never pruned.** Only the individual round records age out, so a player's record
does not shrink when their oldest flips pass the window.

---

## The house cut

```yaml
tax:
  default: 0.05        # 5% of the pot
  per-currency:
    tokens: 0.03
    gems: 0.0
```

Taken out of the pot before the winner is paid, and removed from the economy rather than
redistributed. A currency with no entry under `per-currency` uses `default`. Players holding
`xprison.coinflip.bypass.tax` pay nothing.

### Nothing else may touch a payout

A pot is not income. It is currency two players already owned, taken from both and handed to one of
them — so a multiplier applied to it creates currency out of nothing, and one applied to a refund
hands back more than was taken.

Coinflip pins its own payouts and refunds to the exact figure it calculated. If another plugin
changes one, Coinflip puts it back and names it once in the console:

```
[Coinflip] Another plugin changed a coinflip COINFLIP_WIN from 1900 to 3800 tokens.
Coinflip has put it back: a pot is currency that already existed, so scaling it would create
currency out of nothing. Restrict that plugin's multiplier to mining causes.
```

If you see that, the fix belongs in the other plugin — restrict its multiplier to `MINING` and
`MINING_OTHERS` rather than letting it apply to every `ReceiveCause`.

---

## Wagers

```yaml
wager:
  min: "1000"
  max: "0"             # 0 = no ceiling
  allowed-currencies:
    - all              # or a list of internal names: [money, tokens]
```

Amounts accept the same short forms as `/currency give` — `1000`, `10K`, `25M`, `10Q`. Players with
`xprison.coinflip.bypass.limits` ignore both bounds.

All amounts are exact `BigDecimal` end to end, so OP-scale balances above 10²⁰ wager and pay out
without losing a single digit.

### Balance caps

If a currency has a `max-amount`, a join is **refused up front** when the pot would not fit in
either player's account. X-Prison clamps a credit that would exceed the cap, so the alternative is a
player winning a pot and quietly receiving less than the stake they put in.

---

## Menus

`/cf` opens the board: every open game, paginated, with the information book and the Statistics
screen across the top and your own game beside them.

Games are **posted by command**, not from a menu — there is no create screen. The board is for
seeing what is on offer and taking it.

| Menu | YAML key | Purpose |
|---|---|---|
| Board | `gui.menu` | Every open game, paginated |
| Confirmation | `gui.confirm` | Joining a game, and self-exclusion |
| Statistics | `gui.stats` | One icon per currency |
| Coinflip Game | `gui.result` | The reel, and the winner it settles on |

Any item in any menu takes `material`, `name`, `lore`, `custom_model_data`, `glow` and an optional
base64 `head-texture`. Heads are built once and cached, never per click — building one any other way
makes Paper attempt a Mojang lookup on the main thread.

### Amounts read three ways

Every amount placeholder comes in three spellings, so a lore line can use whichever reads best:

| Placeholder | Renders |
|---|---|
| `%amount%` | The currency's own formatting |
| `%amount_long%` | `100,000,000,000,000,000,000` |
| `%amount_short%` | `100Q`, using your `number-format.suffixes` |

```yaml
- "<gold>| <gray>Amount: <yellow>%amount_long% %currency% <gold>(%amount_short%)"
```

### Pagination

`content-slots` is the list of slots games are drawn into, and its length is the page size. Previous
and next buttons appear only when there is a page to go to.

```yaml
menu:
  content-slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25]
```

The board redraws on a timer (`menu.refresh-ticks` in `coinflip.yml`) so games posted and taken by
other players appear and disappear without reopening it.

### Confirmation

Joining costs real currency, so it takes a deliberate second click. The confirmation screen is a
3×3 block of green on one side and of red on the other, both spelling out the question:

```yaml
confirm:
  rows: 5
  join:
    confirm-slots: [10, 11, 12, 19, 20, 21, 28, 29, 30]
    cancel-slots: [14, 15, 16, 23, 24, 25, 32, 33, 34]
```

Six rows is the most a chest menu can be; five is what it ships with.

---

## Statistics

One icon per currency, drawn as that currency's own item so the row reads like the rest of your
server:

- **Wins**, **Losses**, **Ratio**
- **Amount won**, **Amount lost**, **Taxes paid**, **Biggest win**

`/cf stats` opens the menu; `/cf stats <player>` prints another player's record as text, which also
works from console. `/cf top <currency> [page]` lists whoever is up overall.

If you run an economy bridge — the [Vault hook](Vault-Economy-Hook), CoinsEngine — the same money is
registered twice, once natively and once by the bridge. Coinflip collapses those into a single row
rather than listing Money twice and splitting one player's record across both.

---

## Responsible gambling

```yaml
self-exclusion:
  enabled: true
  max-days: 30           # the most days one exclusion may run for
  allow-permanent: true
```

```
/cf excludeself <currency> <days>    shut yourself out of one currency
/cf excludeselfpermanent            shut yourself out of everything, for good
/cf unexclude <player>              admin only, lifts every exclusion
```

Exclusion is **per currency**: somebody who wants to stop wagering their tokens has not necessarily
decided to stop wagering everything. The permanent form is the exception and covers the lot.

`max-days` is a cap rather than a clamp - a request above it is refused and names the maximum, rather
than silently becoming something shorter than was asked for.

Both go through a confirmation screen, both cancel any game the player has up in that currency and
refund it, and both survive a restart. A timed exclusion **cannot be cut short** by triggering it
again.

There is deliberately no button for this in the menu — it is not something to click past on the way
to a wager. It is enforced at every route into the addon: opening the menu, creating, and joining.

---

## Broadcasts

```yaml
broadcast:
  enabled: true
  permission: ""              # blank = everyone sees them
  default-threshold: "1T"     # 0 never announces
  per-currency:
    tokens: "100T"
```

A payout at or above the threshold is announced to the server and plays the `big-win` cue. The
message itself is `big-win-broadcast` in `coinflip-messages.yml`.

---

## Crash safety

Two rules give the addon its crash behaviour, and both are about ordering.

**The wager is taken before the game is recorded.** A row that exists was therefore always paid for,
so refunding it can never create currency.

**The round is recorded before the winner is paid.** A decided round is durable before any money
moves on it, so a payout lost to a shutdown is completed on the next startup rather than vanishing.

On startup:

| What was left behind | What happens |
|---|---|
| A decided round whose payout never landed | The winner is paid, once |
| An open game | Closed and refunded — its owner is by definition no longer connected |
| A game interrupted mid-join | **Both** wagers refunded |

Two players clicking the same game in the same tick is settled by a compare-and-set: exactly one
join succeeds, and the other is told the game is gone.

---

## Commands

| Command | Permission | What it does |
|---|---|---|
| `/cf` | `xprison.coinflip.use` | Open the board |
| `/cf create <currency> <amount>` | `xprison.coinflip.use` | Put a coinflip up |
| `/cf cancel` | `xprison.coinflip.use` | Take yours back down |
| `/cf join <player>` | `xprison.coinflip.use` | Join the coinflip that player has up |
| `/cf seed [seed]` | `xprison.coinflip.use` | View or set the seed you contribute |
| `/cf stats [player]` | `xprison.coinflip.use` | Your record, currency by currency |
| `/cf stats <someone else>` | `xprison.coinflip.stats.others` | Reading another player's record |
| `/cf top <currency> [page]` | `xprison.coinflip.use` | Who is up on the house |
| `/cf fair` | `xprison.coinflip.use` | Toggle fairness details on results |
| `/cf verify <id>` | `xprison.coinflip.use` | Check a flip for yourself |
| `/cf help [page]` | `xprison.coinflip.use` | The command listing, paginated |
| `/cf excludeself <currency> <days>` | `xprison.coinflip.use` | Shut yourself out of one currency |
| `/cf excludeselfpermanent` | `xprison.coinflip.use` | Shut yourself out for good |
| `/cf unexclude <player>` | `xprison.coinflip.admin` | Let somebody back in |
| `/cf open <player>` | `xprison.menu.other` | Open the board on someone's screen (NPC support) |
| `/cf reload` | `xprison.coinflip.reload` | Reload every config file |

**Aliases:** `/coinflip`. The command name and its aliases are set in `coinflip.yml` under `command`,
and `command.permission` can be left blank to let everybody use it.

`/cf help` lists them a page at a time, built from the commands themselves rather than a hand-written
block, so it can never drift from what the addon actually does. A player only ever sees the lines
they have permission to run, and the page count is worked out after that filtering - so the footer
never promises a page that turns out to be empty. Set `help.entries-per-page` in `coinflip.yml`.

Two permissions are worth granting deliberately: `xprison.coinflip.bypass.limits` lifts the wager
bounds, and `xprison.coinflip.bypass.tax` pays no house cut.

---

## Sounds

Every cue is configurable, and any of them can be silenced with `enabled: false` or `sound: none`.
Names accept both spellings — `BLOCK_BARREL_OPEN` and `block.barrel.open`.

```yaml
sounds:
  menu-open:    { enabled: true, sound: BLOCK_BARREL_OPEN,      volume: 0.5, pitch: 1.4 }
  game-created: { enabled: true, sound: BLOCK_LEVER_CLICK,      volume: 0.8, pitch: 1.2 }
  flip-tick:    { enabled: true, sound: BLOCK_NOTE_BLOCK_HAT,   volume: 0.4, pitch: 1.0 }
  win:          { enabled: true, sound: ENTITY_PLAYER_LEVELUP,  volume: 0.8, pitch: 1.4 }
  lose:         { enabled: true, sound: ENTITY_VILLAGER_NO,     volume: 0.7, pitch: 0.9 }
```

`flip-tick` climbs in pitch as the coin slows, so the reveal has somewhere to land.

---

## Custom Events (for Developers)

Events live in `dev.drawethree.xprison.coinflip.api.event`.

| Event | Cancellable | When fired |
|---|---|---|
| `CoinflipCreateEvent` | ✅ | Before a game is posted and before the wager is taken. The wager is mutable |
| `CoinflipAcceptEvent` | ✅ | Before the joining player's wager is taken |
| `CoinflipResolveEvent` | ❌ | After the round is recorded and the winner paid |
| `CoinflipExpireEvent` | ❌ | When a game is closed without a join — a disconnect, or an unregistered currency |
| `CoinflipCancelEvent` | ❌ | When a player cancels their own game |

All extend `CoinflipEvent`, which exposes `getGame()`. `CoinflipResolveEvent` also exposes
`getRound()` — the full record including the fairness proof and the id for `/cf verify` — plus
`getWinner()`, `getLoser()`, `getPot()`, `getTaxAmount()` and `getPayout()`.

Amounts on every event are exact `BigDecimal`. Changing a wager on `CoinflipCreateEvent` is
re-validated against the configured limits before it is taken, because the original amount passed
those checks and the new one has not.

---

## Storage

Four tables in the X-Prison database:

| Table | Holds |
|---|---|
| `xprison_coinflip_games` | Games currently up |
| `xprison_coinflip_rounds` | Settled rounds with their fairness proof, pruned on the window |
| `xprison_coinflip_stats` | Running totals per player, per currency |
| `xprison_coinflip_players` | Fairness-detail and self-exclusion settings |

Amounts are stored as text rather than numbers, because SQLite has no exact decimal type and would
round OP-scale wagers. Leaderboards are therefore ranked in Java, not in SQL.

### Upgrading from 1.0.x

Nothing to do. On first startup the addon reads your old `xprison_coinflip_history` table, folds
every round into the new tables and into each player's running totals, then renames the original to
`xprison_coinflip_history_legacy` — kept, not dropped. Any wager the old version left open is
refunded on that same startup.

Migrated flips carry no fairness proof, because those flips were never provably fair. `/cf verify`
says so plainly rather than pretending otherwise.

---

## Troubleshooting

**A win paid out more than the pot**
Another plugin is multiplying `PlayerCurrencyReceiveEvent` for every cause instead of just mining.
Coinflip undoes it and names the amount in the console — restrict that plugin's multiplier to
`MINING` and `MINING_OTHERS`.

**"Currency module is not available" on startup**
Coinflip needs the Currency module enabled. Check `config.yml`.

**A currency does not appear in Statistics**
Verify it is registered in `currencies.yml` and enabled. If you use `allowed-currencies`, make sure
its internal name is in the list, or set it to `["all"]`.

**A flip cannot be verified**
Flips are only kept for `fair.retention-days`. Past that the round is gone, though the players' win
and loss totals remain. Raise the window, or set it to `0` to keep every round forever.

**Games cannot be posted after an update, with a console error about the games table**
Coinflip rebuilds that table automatically when an older layout is detected, after refunding whatever
it held. If the console says it could not drop it, drop `xprison_coinflip_games` by hand and restart
— it only ever holds games that are currently up.

---

## Related Pages

- [Currencies](Currencies)
- [Casino](Casino)
- [Commands & Permissions](Commands-&-Permissions)
- [Developer API](Developer-API)

---

## Season reset

Since 1.1.0 Coinflip joins the core [Season Reset](Season-Reset): every open wager is refunded first, then history, totals, settings and self-exclusions are wiped. Requires X-Prison 2026.3.14.0+.

## Translations

Since 1.2.0 the addon follows each player's [`/xprison language`](Translations#each-player-picks-a-language)
(X-Prison 2026.3.15.1+). German, Spanish, French and Brazilian Portuguese are included for `coinflip-gui.yml` and `coinflip-messages.yml`.
Your edited lines always win. To change a translation, write the line in
`plugins/X-Prison/lang/addons/Coinflip/<language>/<same file name>` - see [Translations](Translations#addons).
