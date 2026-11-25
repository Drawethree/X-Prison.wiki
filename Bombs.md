# Bombs

The Bombs module adds throwable explosive items that clear large areas of a mine in a single use. Bombs come in configurable size tiers (Tiny to Mega) and are given to players via admin commands or crate/vote rewards.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Config (no DB) |
| Throw trigger | Right-click (configurable) |
| Impact point | The block you click, or up to `throw-distance` blocks ahead when clicking the air (packet/virtual mines supported) |
| Explosion delay | Configurable per type, counted from landing (default: 3 s) |
| Flight animation | Cosmetic TNT flies from the hand to the impact point; toggle + concurrency cap in `bombs.yml` |
| On explode | Sells if player's AutoSell is on, else blocks go to inventory (never lost) |
| Blocks broken | Not counted by default - `count-blocks-broken: true` makes bomb blocks count like mined blocks (block rewards, quests, Momentum) |
| Custom model data | Yes — plus `item_model` / `tooltip_style` on 1.21.3+ ([Item Models & Tooltips](Item-Models-and-Tooltips)) |
| Throw cooldown | Configurable (default: 3 s) |
| Where usable | Only inside a region flagged `mine-bombs: ALLOW` |
| Blocks affected | Only blocks belonging to a mine, never the surrounding world |

---

## Default Bomb Types

| Type | Explosion Radius | Material |
|------|-----------------|---------|
| Tiny | 3 | TNT |
| Small | 5 | TNT |
| Normal | 7 | TNT |
| Large | 10 | TNT |
| Mega | 15 | NETHER_STAR |

All values are configurable in `bombs.yml`.

---

## Commands

```
/bombs give <player> <type> <amount>    Give a bomb to a player (offline players get it in /lostitems)
/bombs list                             List all configured bomb types
```

**Aliases:** `/bombs` → `/bomb`

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.bombs.admin` | All bomb commands |

---

## How a throw works

The impact point is decided the moment the player right-clicks - there is no physics involved, which is what makes bombs work on packet ("virtual") mines where the server has no real blocks:

1. **Right-click a block** - the bomb lands on that block, on the side the player is looking at. Virtual mine blocks count as solid.
2. **Right-click the air** (or drop the bomb, if `PlayerDropItemEvent` is a trigger) - the bomb flies up to `throw-distance` blocks ahead, stops in front of the first block in its way and drops onto the surface below.
3. A TNT flies from the player's hand to the impact point, sits there blinking for `explosion_delay` seconds, then explodes with the explosion burst and the configured `explode_sound`. `explosion_delay: 0` explodes it the moment it lands.

The TNT is purely cosmetic. Killing it, a chunk unload or another plugin cancelling its spawn changes nothing - the explosion always happens at the resolved impact point. Cancelling `BombThrowEvent` leaves the bomb in the inventory and starts no cooldown.

**Performance** - every flying bomb costs one entity teleport per tick, and all active bombs share a single scheduler task. Two keys bound that cost:

```yaml
# Visuals of a thrown bomb
animation:
  # Fly the TNT from the player's hand to the impact point.
  # false = the TNT appears at the impact point and just blinks there until it explodes.
  flight: true
  # Server-wide cap on bombs flying at the same moment. Bombs thrown above the cap skip the flight and still explode normally.
  max-concurrent-flights: 30
```

The explosion itself (scanning and removing the blocks) is the expensive part and is unaffected by these keys.

**Blocks broken** - by default a bomb does *not* add its blocks to the player's blocks-broken counter, the same as the AoE enchants (`countBlocksBroken: false` in their JSON). The blocks are still sold or collected, lucky blocks still roll and the mine still counts them towards its reset. Flip the key to make bombs count as mined blocks, which also fires `XPrisonBlockBreakEvent` so block rewards, quests and addons such as Momentum pick them up:

```yaml
count-blocks-broken: false
```

---

## Configuration Tips

**Explosion particle** (since 2026.3.15.3) — `explode_particle` sets the particle a bomb shows when it explodes. It defaults to `EXPLOSION_EMITTER` (the look bombs always had); `NONE` turns it off. Any particle that needs no extra data works, such as `FLAME`, `CLOUD`, `LAVA`, `FIREWORK` or `SOUL_FIRE_FLAME`. `explode_particle_count` sets how many spawn; above `1` they are spread across the blast radius. An unknown particle, or one that needs extra data (such as `DUST` or `BLOCK`), logs a warning on start and falls back to `EXPLOSION_EMITTER`.

**Adding bomb types** — each entry in `bombs.yml` defines a bomb type with:

```yaml
bombs:
  tiny:
    radius: 3
    drop_sound: ENTITY_TNT_PRIMED
    explode_sound: ENTITY_GENERIC_EXPLODE
    explode_particle: EXPLOSION_EMITTER
    explode_particle_count: 1
    explosion_delay: 3
    item:
      material: TNT
      name: "<red>Tiny Bomb"
      lore:
        - "<gray>Radius: <white>3"
      custom_model_data: 0
      # item_model: 'nexo:tiny_bomb'      # optional, 1.21.3+
      # tooltip_style: 'nexo:explosive'   # optional, 1.21.3+
```

The resource-pack keys live under the bomb's `item:` section. Before this release
`custom_model_data` there was ignored.

**Throw distance** - `throw-distance` (blocks, default `5`) is how far a bomb travels when the player right-clicks the air or drops it. It is ignored when a block is clicked - the bomb lands on that block.

**Bombs only work inside mines** — a bomb can only be thrown inside a WorldGuard region that has the `mine-bombs` flag set to `ALLOW`, exactly like the `upc-enchants` flag used by area enchants. Anywhere else the throw is cancelled, the bomb stays in the player's inventory, and they are shown the `not_in_mine` message.

This exists because an explosion only ever removes blocks that belong to a mine — a bomb thrown at spawn or in a hub was silently consumed and broke nothing, costing the player the bomb for no reason. The flag stops the throw before that happens.

Mines created by X-Prison get the flag automatically (it ships in `mines.yml` under `region-settings.flags`). For **hand-made regions and private mines**, set it yourself:

```
/rg flag <region> mine-bombs allow
```

For **private mines**, flag the whole plot region, not just the inner mine region. Players stand on the mine wall or elsewhere in their plot when they throw, and the explosion is filtered to mine blocks anyway, so the surrounding build is never at risk:

```yaml
    mine:
      wg-flags:
        block-break: ALLOW
        upc-enchants: ALLOW
        mine-bombs: ALLOW
    region:
      wg-flags:
        build: DENY
        block-break: DENY
        mine-bombs: ALLOW
```

> **Upgrading?** Regions created before this version do not have the flag. Run the command above on every mine region (and add `mine-bombs: ALLOW` to your private-mine plugin's schematic flags) or bombs will do nothing there.

**Throw cooldown** — set `throw-cooldown` (seconds) to prevent players from spamming bombs. The cooldown is shared across all bomb types.

**AutoSell on explode** — blocks cleared by a bomb are never destroyed for nothing. If the player has **AutoSell on**, they are sold at the current AutoSell prices (the `items_sold` message). If AutoSell is **off**, or a block has no configured sell price, the blocks are placed into the player's **inventory** instead (the `items_collected` message), exactly like the area enchants. This works on both normal and packet/virtual mines.

**Granting bombs via rewards** — use the `/bombs give` command in crate or vote reward configs:
```
bombs give %player% mega 1
```

---

## Related Pages

- [bombs.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/bombs.yml)
- [AutoSell](https://github.com/Drawethree/X-Prison/wiki/AutoSell)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
