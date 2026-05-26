# Vault Economy Hook

The Vault Economy Hook is a free addon for X-Prison that bridges the [Vault](https://www.spigotmc.org/resources/vault.34315/) economy API into X-Prison's currency system. Once installed, any Vault-compatible economy plugin (EssentialsX Economy, CMI Economy, etc.) is automatically available as an X-Prison currency under the internal name **`vault`**.

This is useful if you want X-Prison features such as Auto-Sell, rank-up costs, or multipliers to work with your existing Vault-based economy rather than (or alongside) X-Prison's own token/gem currencies.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | Any supported version |
| **Vault** | [spigotmc.org/resources/vault.34315](https://www.spigotmc.org/resources/vault.34315/) |
| **A Vault Economy provider** | EssentialsX, CMI, or any other economy plugin that registers with Vault |

---

## Installation

1. Make sure **Vault** and a Vault Economy provider are already installed.
2. Download `XPrisonVaultEconomyHook-*.jar` from the [Releases](https://github.com/Drawethree/X-Prison/releases) page or your download platform.
3. Place the JAR inside `plugins/X-Prison/addons/`.
4. Restart the server (do not use `/reload`).
5. The addon registers the Vault currency with X-Prison automatically. A warning is printed to console if Vault or the economy provider is not found.

---

## Usage

After installation, the currency internal name `vault` is available in any X-Prison configuration that accepts a currency name.

**Examples:**

`autosell.yml` — pay players in Vault money instead of tokens:
```yaml
currency: "vault"
```

`ranks.yml` — set rank-up costs in Vault money:
```yaml
  currency: "vault"
```

The currency display name, prefix, suffix, and number format are all read directly from your Vault Economy provider — no configuration needed in X-Prison.

---

## Notes

- The currency is registered as `vault` (lowercase). Use exactly this string wherever X-Prison expects a currency name.
- Vault's `fractionalDigits()` value determines the decimal places in the number format.
- Balances are stored and managed entirely by the Vault Economy provider — X-Prison does not maintain a separate balance for this currency.
- If Vault or the economy provider is absent at startup, the addon prints a warning and the `vault` currency is not registered (no crash).
