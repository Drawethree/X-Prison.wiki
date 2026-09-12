# History

The History module keeps a persistent log of significant events for each player — rank-ups, prestiges, rebirths, currency changes, multiplier grants, gang activity, and auto-miner modifications. Players and admins can browse the log through a filterable GUI.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| GUI | Filterable inventory menu |
| Tracked automatically | Yes — no player action required |

---

## Tracked Events

| Event | Logged When |
|-------|------------|
| Currency received | Player gains currency (mining, commands, etc.) |
| Currency lost | Player spends or loses currency |
| Rank up | Player ranks up |
| Prestige | Player prestiges |
| Rebirth | Player rebirths |
| Multiplier received | Player is given a personal multiplier |
| Gang created | Player creates a gang |
| Gang disbanded | Player's gang is disbanded |
| Gang joined | Player joins a gang |
| Gang left | Player leaves a gang |
| AutoMiner time added | Admin adds auto-miner time |
| AutoMiner session | AutoMiner cycle completes |

---

## Commands

```
/history <player>     Open a player's history GUI (the name is required - use your own to see yours)
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.history` | Use `/history` - it is a staff lookup, so the node is not granted by default |
| `xprison.mainmenu.history` | Access history from the main menu |

---

## Configuration

The History module has its own [`history.yml`](https://github.com/Drawethree/X-Prison/wiki/history.yml). It controls automatic cleanup, how much is loaded per view, and which event types are recorded.

### Automatic cleanup (prevents database bloat)

On busy servers the history table can grow very large. The `retention` section keeps it in check:

| Setting | Default | Description |
|---------|---------|-------------|
| `retention.max-age-days` | `30` | History entries older than this are deleted automatically. Set to `0` to keep everything forever. |
| `retention.cleanup-interval-minutes` | `60` | How often the cleanup task runs. It also runs once shortly after startup. |
| `retention.clean-on-startup` | `true` | Run a cleanup pass against existing data on startup — trims already-bloated tables after updating. |

> **Upgrading:** with the defaults, history older than 30 days is removed on first startup. If you want to keep older records, raise `max-age-days` (or set it to `0`) **before** starting the updated plugin.

### View limit

| Setting | Default | Description |
|---------|---------|-------------|
| `view-limit` | `100` | How many of the most-recent entries `/history` loads. Lower values keep the menu fast on large tables. |

### Per-event logging

Under `log-events`, toggle each tracked event on or off. Turning the high-volume ones off
(`currency-receive`, `currency-lose`, `automine`) dramatically reduces how fast the database grows:

```yaml
log-events:
  currency-receive: true
  currency-lose: true
  rankup: true
  prestige: true
  gang: true
  multiplier: true
  automine: true
  automine-time: true
```

Performance note: the history table is automatically indexed, so opening `/history` and clearing a player's history stay fast even on large databases.

---

## Related Pages

- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
