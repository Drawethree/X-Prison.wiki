# Currencies

The Currencies module is the economic backbone of X-Prison. It manages one or more currency types (money, tokens, gems, or any custom currency you define), handles player balances, physical item redemption, and player-to-player transfers.

---

## Overview

| Feature | Details |
|---------|---------|
| Default currencies | Money, Tokens, Gems |
| Storage | Database (H2 / SQLite / MySQL) |
| Custom currencies | Yes — via API or `currencies.yml` |
| Physical items | Yes — right-click a paper/sunflower/emerald item |

---

## Commands

Each currency gets its own root command, configured via `command-name` in `currencies.yml` (defaults: `/money`, `/tokens`, `/gems`).

```
/<currency> balance [player]
/<currency> give <player> <amount>
/<currency> pay <player> <amount>
/<currency> remove <player> <amount>
/<currency> set <player> <amount>
/<currency> withdraw <amount>
/<currency> help
```

| Subcommand | Description |
|-----------|-------------|
| `balance [player]` | View your (or another player's) balance |
| `give <player> <amount>` | Admin: add currency to a player |
| `pay <player> <amount>` | Transfer currency to another online player |
| `remove <player> <amount>` | Admin: remove currency from a player |
| `set <player> <amount>` | Admin: set a player's balance to an exact amount |
| `withdraw <amount>` | Convert balance into a physical currency item |
| `help` | Show the help menu |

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

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_currency_<name>_bal%` | Balance, formatted with suffix (1M, 1B…) |
| `%xprison_currency_<name>_bal_raw%` | Balance as a raw number |
| `%xprison_currency_<name>_display_name%` | Currency display name |
| `%xprison_currency_<name>_prefix%` | Currency prefix symbol |
| `%xprison_currency_<name>_suffix%` | Currency suffix symbol |

Replace `<name>` with the internal currency name (e.g. `money`, `tokens`, `gems`).

---

## Configuration Tips

**Adding a currency** — add a new entry under `currencies:` in `currencies.yml`. Set a unique `name`, a `display-name`, and the `command-name` players will use.

**Physical items** — configure the item material, display name, and value under `withdraw-item`. Players right-click the item to redeem it for balance.

**Starting balance** — set `default-balance` to give new players an initial amount of that currency.

---

## Related Pages

- [currencies.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/currencies.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
- [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API)
