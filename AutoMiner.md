# AutoMiner

The AutoMiner module lets players purchase timed auto-mining sessions. While active, the plugin periodically executes reward commands (currency, etc.) on the player's behalf and increments their block-broken counter — simulating passive mining without the player needing to do anything.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Region-based | Yes — each auto-miner region can have different rewards |
| Time unit | Seconds (stored as remaining seconds) |
| Reward cycle | Configurable interval per region (default: 5 s) |
| Block count | Each cycle increments the player's blocks-mined stat |

---

## Commands

```
/autominer                          View your remaining auto-miner time
/autominer time                     Show detailed time remaining
/autominer give <player> <seconds>  Admin: add auto-miner time to a player
/autominer remove <player> <secs>   Admin: remove auto-miner time from a player
```

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.autominer.admin` | Admin commands (give/remove time) |
| `xprison.autominer.info` | View own auto-miner info |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_autominer_time%` | Time remaining, human-readable (e.g. `1h 23m 45s`) |

---

## Configuration Tips

**Defining regions** — configure auto-miner regions under `auto-miner-regions` in `autominer.yml`. Each region entry needs:

```yaml
auto-miner-regions:
  mine_a:
    region: "mine_a"          # WorldGuard region name
    reward-period: 5          # seconds between reward cycles
    blocks-broken: 5          # blocks credited per cycle
    commands:
      - "xprison tokens give %player% 50"
      - "xprison money give %player% 100"
```

**Multiple regions** — you can define as many regions as you like. Each region can reward different amounts, making premium mines more valuable for auto-miners.

**Granting time** — use `/autominer give <player> <seconds>` or reward it through crate/vote commands using the same console command.

---

## Related Pages

- [autominer.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autominer.yml)
- [Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
