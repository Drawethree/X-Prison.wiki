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
/history [player]     Open the history GUI (own or another player's)
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.history` | Open the history GUI |
| `xprison.mainmenu.history` | Access history from the main menu |

---

## Configuration Tips

The History module has no standalone config file. Event logging is always on for all enabled modules. If you want to reduce database growth on very active servers, consider periodically pruning old history entries directly in the database (no built-in purge command exists yet).

---

## Related Pages

- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
