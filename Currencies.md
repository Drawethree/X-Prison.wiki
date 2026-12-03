# Currencies

The Currencies module is the economic backbone of X-Prison. It manages one or more currency types (money, tokens, gems, credits, or any custom currency you define), handles player balances, physical item redemption, and player-to-player transfers.

---

## Overview

| Feature | Details |
|---------|---------|
| Default currencies | Money, Tokens, Gems, Credits |
| Storage | Database (H2 / SQLite / MySQL) |
| Custom currencies | Yes — via API or `currencies.yml` |
| Physical items | Yes — right-click a paper/sunflower/emerald/nether star item |

---

## Commands

Each currency gets its own root command named after its key in `currencies.yml` (defaults: `/money`, `/tokens`, `/gems`, `/credits`). `/<currency>` on its own shows your balance.

```
/<currency> balance [player]
/<currency> give <player> <amount>
/<currency> pay <player> <amount>
/<currency> remove <player> <amount>
/<currency> set <player> <amount>
/<currency> withdraw <amount>
/<currency> top [page]
/<currency> help
```

| Subcommand | Description |
|-----------|-------------|
| `balance [player]` | View another player's balance (offline players included). Needs `xprison.currency.command.balance`; your own balance is `/<currency>` with no permission |
| `give <player\|@online\|@all> <amount> [-s]` | Admin: add currency to one player, everyone online, or every player who has ever joined. `-s` gives it silently, without telling the receiving player |
| `pay <player> <amount>` | Transfer currency to another online player |
| `remove <player> <amount> [-s]` | Admin: remove currency from a player. `-s` removes it without any message |
| `set <player> <amount> [-s]` | Admin: set a player's balance to an exact amount. `-s` sets it without any message |
| `withdraw <amount>` | Convert balance into a physical currency item |
| `top [page]` | Show the richest players for this currency |
| `help` | Show the help menu |

---

## Bound currencies

Each currency takes a `transferable` flag:

```yaml
  prestige_points:
    display-name: 'Prestige Points'
    transferable: false
```

A **bound** currency cannot be paid to another player, and cannot be withdrawn into a physical note
either — a note is a transfer by another route, so both doors are closed. Use it for anything that
gates progression, so a ladder cannot simply be bought for someone by a richer friend.

Defaults to `true` when the key is missing, so an existing `currencies.yml` changes nothing on
update. The **shipped** file binds `money` and `gems` and leaves `tokens` and `credits` transferable - the
bundled economy uses tokens as the trade currency, the other two as progression, and credits as the
premium currency.

### Credits

`credits` ships as the **premium / store currency** (since 2026.3.10.2). Players start with `0`, and
nothing in the plugin is priced in credits, so they only enter the economy through `/credits give`,
your store commands (Tebex, CraftingStore, ...), votes, crates or reward entries you point at them.
They get the same commands, placeholders (`%xprison_currency_credits_bal%`), leaderboard, multiplier
caps and dashboard editing as every other currency.

The currency list is yours, so the config updater never adds entries to it: a server updating from an
older version keeps its three currencies. To add credits, paste the `credits:` block from
[currencies.yml](currencies.yml) under `currencies:` and run `/xprison reload`.

---

## Turning a currency off

Set `enabled: false` on a currency in `currencies.yml` and it is not loaded at all: no command,
no balances, no placeholders. The console says so once at startup:

```
[X-Prison] Currency gems is disabled - anything priced in it will not work.
```

That warning is the whole story, so take it literally. Anything still priced in the currency you
switched off stops working — enchants with `"currency": "GEMS"` cannot be bought, and the same goes
for any shop, crate or addon that pays out in it. Run `/xprison lint` after disabling one: it lists
every enchant left pointing at a currency that is not registered, so you can repoint or disable them
in the same pass.

> Disable the matching tab too. The pickaxe menu's currency tabs come from
> `enchant_menu.currency-enchants-items` in `enchants.yml`, which is a separate list — switching a
> currency off in `currencies.yml` does not remove its tab. Set `enabled: false` on the matching tab
> as well, and set `"enabled": false` on the enchants priced in it, so players are not left clicking
> a tab that cannot sell them anything.

---

## Leaderboards

`/<currency> top` ranks players by balance, and works for every currency including any you add
yourself. Everything about it is configured under `leaderboard:` in `currencies.yml`:

| Option | Description |
|--------|-------------|
| `players-per-page` | How many players one page shows |
| `max-pages` | How far players can page back. Higher values mean heavier queries |
| `cache-seconds` | Results are cached for this long so a busy server cannot hammer the database |
| `unknown-player-name` | Shown when a UUID on the board has never been seen on this server |
| `format` | The layout. A line starting with `{FOR_EACH_PLAYER}` is repeated once per player |

The `format` list accepts `%currency%`, `%currency_name%` and `%page%` anywhere. On a
`{FOR_EACH_PLAYER}` line you also get `%position%`, `%player%`, `%amount%` and `%amount_raw%`.

The same data is available to holograms and scoreboards through
`%xprison_currency_<name>_top_1_name%` and `_top_1_amount%` — see
[Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders).

---

## Paying everybody at once

`give` accepts two special targets:

- **`@online`** — every player currently on the server.
- **`@all`** — every player who has ever joined. This one asks for a typed confirmation first,
  because it cannot be undone:

```
/tokens give @all 1000000
> This gives 1,000,000 Tokens to 412 known player(s) and cannot be undone.
> Run /tokens give @all 1000000 confirm to confirm.
```

The command in that prompt is **click-to-run**, and `confirm` also tab-completes, so there is
nothing to retype.

Both run as one batched job off the main thread and report how many accounts were touched. Useful
after downtime, when you want to compensate everyone without writing a loop.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.currency.admin` | Access all admin subcommands (give, remove, set) |
| `xprison.currency.command.balance` | Use the balance subcommand |
| `xprison.currency.command.give` | Use the give subcommand |
| `xprison.currency.command.pay` | Use the pay subcommand |
| `xprison.currency.command.remove` | Use the remove subcommand |
| `xprison.currency.command.set` | Use the set subcommand |
| `xprison.currency.command.withdraw` | Use the withdraw subcommand |
| `xprison.currency.top` | `/<currency> top` - open to everyone unless explicitly denied |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_currency_<name>_bal%` | Balance, formatted with suffix (1M, 1B…) |
| `%xprison_currency_<name>_bal_raw%` | Balance as a raw number |
| `%xprison_currency_<name>_display_name%` | Currency display name |
| `%xprison_currency_<name>_prefix%` | Currency prefix symbol |
| `%xprison_currency_<name>_suffix%` | Currency suffix symbol |

Replace `<name>` with the internal currency name (e.g. `money`, `tokens`, `gems`, `credits`).

---

## Configuration Tips

**Adding a currency** — add a new entry under `currencies:` in `currencies.yml`. The key is the currency's name, its command and what enchants and ranks refer to it by; give it a `display-name` and the rest can be copied from `tokens`.

**Starting balance and cap** — `starting-amount` is what a new player begins with; `max-amount` is the ceiling (`"1E48"` in the shipped file, which is effectively unlimited).

**Number format** — `format` is a `DecimalFormat` pattern for the full number (`#,##0.##`). With `short-format: true` large amounts are abbreviated (`1.5M`, `2.3B`) using the suffix ladder from `number-format.suffixes` in `config.yml`, and the abbreviated mantissa follows the same `format` pattern - `'#'` gives `6T`, `'#.#'` gives `5.5T`. `trim-zeros: true` drops trailing decimal zeros in both forms (`5.00k` becomes `5k`). `prefix` and `suffix` wrap the result (`$1.5M`, `1.5M ✪`).

**Physical items** — `physical-item` is the note a player gets from `/<currency> withdraw`: material, custom model data, name and lore, with `%amount%` available. Right-clicking it redeems the balance. Bound currencies (`transferable: false`) cannot be withdrawn.

---

## Related Pages

- [currencies.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/currencies.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
- [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API)
