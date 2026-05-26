# PlayerPoints Hook

The PlayerPoints Hook is a free addon for X-Prison that integrates [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) into X-Prison's currency system. Once installed, PlayerPoints' point balance is available as an X-Prison currency under the internal name **`playerpoints`**.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | Any supported version |
| **PlayerPoints** | [spigotmc.org/resources/playerpoints.80745](https://www.spigotmc.org/resources/playerpoints.80745/) |

---

## Installation

1. Make sure **PlayerPoints** is already installed and running.
2. Download `XPrisonPlayerPointsHook-*.jar` from the [Releases](https://github.com/Drawethree/X-Prison/releases) page or your download platform.
3. Place the JAR inside `plugins/X-Prison/addons/`.
4. Restart the server (do not use `/reload`).
5. The addon registers the PlayerPoints currency with X-Prison automatically. A warning is printed to console if PlayerPoints is not found.

---

## Usage

After installation, the currency internal name `playerpoints` is available in any X-Prison configuration that accepts a currency name.

**Examples:**

`autosell.yml` — pay players in PlayerPoints instead of tokens:
```yaml
currency: "playerpoints"
```

`ranks.yml` — set rank-up costs in PlayerPoints:
```yaml
  currency: "playerpoints"
```

The currency name, prefix, suffix, and number formatting are all read from PlayerPoints' own locale configuration — no extra setup required in X-Prison.

---

## Notes

- The currency is registered as `playerpoints` (lowercase). Use exactly this string wherever X-Prison expects a currency name.
- PlayerPoints balances are integer-only (whole numbers). The max balance is capped at `Integer.MAX_VALUE` (2,147,483,647).
- Balances are stored and managed entirely by PlayerPoints — X-Prison does not maintain a separate balance for this currency.
- If PlayerPoints is absent at startup, the addon prints a warning and the `playerpoints` currency is not registered (no crash).
