# ExcellentEconomy Hook

The ExcellentEconomy Hook is a free addon for X-Prison that integrates [ExcellentEconomy](https://www.spigotmc.org/resources/excellenteconomy.90541/) (also known as CoinsEngine) into X-Prison's currency system. Every currency defined in ExcellentEconomy is automatically registered with X-Prison, each under its own internal name matching the ExcellentEconomy currency name.

This lets you use any ExcellentEconomy currency — coins, crystals, points, etc. — as the reward currency for Auto-Sell, rank-up costs, multipliers, and other X-Prison features.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | Any supported version |
| **ExcellentEconomy** | [spigotmc.org/resources/excellenteconomy.90541](https://www.spigotmc.org/resources/excellenteconomy.90541/) |

---

## Installation

1. Make sure **ExcellentEconomy** is already installed and configured with at least one currency.
2. Download `XPrisonExcellentEconomyHook-*.jar` from the [Releases](https://github.com/Drawethree/X-Prison/releases) page or your download platform.
3. Place the JAR inside `plugins/X-Prison/addons/`.
4. Restart the server (do not use `/reload`).
5. All ExcellentEconomy currencies are registered with X-Prison automatically. A warning is printed to console if ExcellentEconomy is not found.

---

## Usage

After installation, each ExcellentEconomy currency is available in any X-Prison configuration that accepts a currency name. Use the **ExcellentEconomy currency internal name** (the `name:` value defined in ExcellentEconomy's config, e.g. `coins`).

**Examples:**

`autosell.yml` — pay players in ExcellentEconomy coins instead of tokens:
```yaml
currency: "coins"
```

`ranks.yml` — set rank-up costs in ExcellentEconomy coins:
```yaml
  currency: "coins"
```

Replace `coins` with whatever internal currency name(s) you have configured in ExcellentEconomy.

---

## Notes

- All currencies from ExcellentEconomy are registered at startup — no per-currency configuration is needed in X-Prison.
- Display name, prefix, symbol, max value, starting value, and formatting are all sourced from ExcellentEconomy's currency definition.
- If a currency has `decimal: false` set in ExcellentEconomy, trailing zeros are trimmed in X-Prison's display.
- Balances are stored and managed entirely by ExcellentEconomy — X-Prison does not maintain a separate balance for these currencies.
- If ExcellentEconomy is absent at startup, the addon prints a warning and no currencies are registered (no crash).
- Adding or removing currencies in ExcellentEconomy requires a server restart to re-register them with X-Prison.
