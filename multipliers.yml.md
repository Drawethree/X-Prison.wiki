# Multipliers

The multiplier system lets you boost how much currency players earn when breaking blocks. Three independent layers are applied — they **multiply each other**, not add:

```
final amount = original × global × player × rank
```

For example: a 2× global multiplier combined with a 1.5× player multiplier and a 1.25× rank multiplier yields **3.75×** the base currency amount.

---

## Types of Multipliers

| Type | Scope | Command | Persistent |
|------|-------|---------|------------|
| **Global** | All online players | `/gmulti` | Yes (saved to DB) |
| **Player** | One specific player | `/pmulti` | Yes (saved to DB) |
| **Rank** | Assigned by permission / LuckPerms group | Config only | Permanent while rank held |

### Global Multiplier

Applies to every player on the server. Set it with a duration; it expires automatically and is saved to the database across restarts.

```
/gmulti <currency> <multiplier> <duration> <unit>
/gmulti <currency> reset
```

Example — 2× token multiplier for 2 hours:
```
/gmulti tokens 2.0 2 HOURS
```

### Player Multiplier

A timed boost given to a single player. The player must be online to receive it.

```
/pmulti <player> <currency> <multiplier> <duration> <unit>
/pmulti <player> <currency> reset
```

Example — 1.5× gems multiplier for 30 minutes:
```
/pmulti Steve gems 1.5 30 MINUTES
```

Time units for both commands: `SECONDS` `MINUTES` `HOURS` `DAYS`

### Rank Multiplier

A passive, always-active multiplier that players hold by virtue of their rank permission or LuckPerms group. Rank multipliers do **not** expire and are not stored in the database — they are recalculated from permissions when the player joins and refreshed on a configurable interval.

The highest-matching rank entry wins (entries are checked in config order from top to bottom).

---

## Configuration (`multipliers.yml`)

```yaml
messages:
  multi_received: "<gradient:#FFD700:#FFAA00><bold>MULTIPLIER</bold> <dark_gray>»</dark_gray></gradient> <gray>You've <gradient:#FFD700:#FFAA00><bold>ENABLED</bold></gradient> <gray>%currency% Multiplier x%multiplier% for %time%."
  multi_reset: "<gradient:#FFD700:#FFAA00><bold>MULTIPLIER</bold> <dark_gray>»</dark_gray></gradient> <red>Your %currency% Multiplier was reset."

# ── Rank Multipliers ──────────────────────────────────────────────────────────
# Each key is either a LuckPerms group name (when use-luckperms-groups: true)
# or the suffix of an xprison permission (xprison.multiplier.<key>).
# Under each key, map currency name → multiplier value.
# Players inherit the multiplier for the highest matching rank.
rank-multipliers:
  # Example — uncomment and adapt to your rank names:
  # small:
  #   tokens: 1.25
  #   gems: 1.25
  #   money: 1.25
  # medium:
  #   tokens: 1.5
  #   gems: 1.5
  # legendary:
  #   tokens: 2.0

# true  = match against LuckPerms group name  (e.g. group "vip"   → key "vip")
# false = match against permission suffix      (e.g. perm "xprison.multiplier.vip" → key "vip")
use-luckperms-groups: true

# How often (in seconds) online players' rank multipliers are refreshed.
# Increase this on servers with many players to reduce overhead.
rank-multiplier-update-time: 60

# ── Per-currency caps ─────────────────────────────────────────────────────────
# global-max: ceiling for /gmulti values
# player-max: ceiling for /pmulti values
# Rank multipliers are not capped here.
currency-multipliers:
  money:
    global-max: 10.0
    player-max: 10.0
  tokens:
    global-max: 5.0
    player-max: 7.5
  gems:
    global-max: 5.0
    player-max: 7.5
```

---

## Rank Multiplier Setup

### Using LuckPerms groups (recommended, `use-luckperms-groups: true`)

Add rank keys to `rank-multipliers` that match your LuckPerms group names exactly:

```yaml
use-luckperms-groups: true
rank-multipliers:
  vip:
    tokens: 1.5
  mvp:
    tokens: 2.0
    gems: 1.5
```

Players in the `mvp` group automatically receive a permanent 2× tokens and 1.5× gems bonus.

### Using X-Prison permissions (`use-luckperms-groups: false`)

Each rank key maps to the permission `xprison.multiplier.<key>`. Grant that permission to the relevant rank or group:

```yaml
use-luckperms-groups: false
rank-multipliers:
  vip:
    tokens: 1.5
```

Grant `xprison.multiplier.vip` through your permissions plugin.

---

## How Stacking Works

All three layers are multiplied together at the moment a player earns currency:

| Layer | Value | Result so far |
|-------|-------|--------------|
| Base amount | 100 | 100 |
| × Global (2.0) | ×2 | 200 |
| × Player (1.5) | ×1.5 | 300 |
| × Rank (1.25) | ×1.25 | 375 |

If a layer is inactive (expired or not set), it contributes **1.0** — it is skipped, not zeroed.

---

## Developer API

Access multipliers via `XPrisonMultipliersAPI`:

```java
XPrisonMultipliersAPI multipliersApi = XPrison.getInstance().getAPI().getMultipliersApi();
XPrisonCurrency tokens = XPrison.getInstance().getAPI().getCurrencyApi().getCurrency("tokens");

// Read current state
Multiplier global = multipliersApi.getGlobalMultiplier(tokens);
if (global != null && global.isActive()) {
    double value = global.getMultiplier(); // e.g. 2.0
    Date ends    = global.getEndDate();    // null when no end time
}

// Per-player timed multiplier (requires online player)
PlayerMultiplier pm = multipliersApi.getPlayerMultiplier(player, tokens);

// Rank-based permanent multiplier
PlayerMultiplier rm = multipliersApi.getRankMultiplier(player, tokens);
```

### `Multiplier` interface

| Method | Description |
|--------|-------------|
| `getMultiplier()` | Current multiplier value |
| `setMultiplier(double)` | Replace the value |
| `addMultiplier(double)` | Add to the current value |
| `addDuration(TimeUnit, int)` | Extend the end time (starts from now if expired) |
| `isActive()` | `true` if not expired |
| `getEndDate()` | Expiry as `java.util.Date`, or `null` for permanent |
| `reset()` | Set value to 0 and clear end time |

### `PlayerMultiplier` interface

Extends `Multiplier`. Additional method:

| Method | Description |
|--------|-------------|
| `getOfflinePlayer()` | The `OfflinePlayer` this multiplier belongs to |
