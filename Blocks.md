# Blocks

The Blocks module tracks how many blocks every player has mined over their lifetime on the server. It feeds into leaderboards, milestone rewards, lucky-block triggers, and PlaceholderAPI placeholders.

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | Database |
| Leaderboard | Top 10 players by blocks mined |
| Milestones | Configurable reward thresholds |
| Lucky blocks | Chance-based reward drops fired when a specific block type is mined |

---

## Features

### Milestones
Define block-count thresholds in `block-rewards.yml`. When a player crosses a threshold a list of commands is executed (e.g. `give tokens`, broadcast, etc.).

### Lucky Blocks

> **Deprecated — will be removed in a future release.** Superseded by the
> [Lucky Blocks addon](https://github.com/Drawethree/X-Prison/wiki/Lucky-Blocks). It keeps working,
> and the section ships empty on a new install, so nothing changes for a server already using it
> beyond a reminder in the console on every boot.
>
> The addon is **not a drop-in replacement** — it is a different mechanic. Mining drops a
> collectible item of a rolled rarity that opens after a further number of blocks are mined. It
> cannot key a reward off one block type, and it has no equivalent of `give-block: false`. If you
> depend on either, keep using this section and watch the changelog before you upgrade.

Mark specific block types as "lucky" in the `lucky-blocks` section of `blocks.yml`. When a player mines a block of that type, its rewards are rolled and the winning console commands run, with `%player%` and `%block%` replaced.

The short form runs every command on every block mined:

```yaml
lucky-blocks:
  SPONGE:
    - tokens give %player% 1000
  DIAMOND_BLOCK:
    - tokens give %player% 5000
    - xprison broadcast %player% hit a diamond lucky block!
```

The full form adds drop chances:

```yaml
lucky-blocks:
  EMERALD_BLOCK:
    # 5% of mined Emerald Blocks are lucky
    chance: 5.0
    # each lucky one grants exactly one drop, weighted by chance
    pick-one: true
    rewards:
      - chance: 70.0
        commands:
          - 'tokens give %player% 1000'
      - chance: 29.0
        messages:
          - '<green>Lucky! <white>You found <green>10 Gems<white>!'
        commands:
          - 'gems give %player% 10'
      - chance: 1.0
        sound: ENTITY_PLAYER_LEVELUP
        messages:
          - '<gold><bold>JACKPOT! <white>A Legendary Key dropped out of that <gold>%block%<white>!'
        commands:
          - 'crate give %player% legendary 1'
```

| Key | Default | Description |
|-----|---------|-------------|
| `chance` | `100` | % chance (0–100) that mining the block is lucky at all |
| `pick-one` | `false` | `true` = exactly one reward is drawn, weighted by its `chance`. `false` = every reward rolls its own `chance` independently, so several can fire at once |
| `give-block` | `true` | `true` = the block also drops/sells as usual. `false` = the block is consumed and only its rewards are granted |
| `rewards` | — | List of drops. Each entry is either a plain command line (always granted) or a block with `chance`, `commands`, `messages` and `sound` |

- A reward's `chance` defaults to `100`. When `pick-one: true` it acts as a **weight** — three rewards at `70`/`29`/`1` are drawn 70%, 29% and 1% of the time.
- **Prize only, no block.** Set `give-block: false` and mining the block hands out its rewards and nothing else — no item in the inventory, no vanilla drop and no auto-sell money:

  ```yaml
  lucky-blocks:
    SPONGE:
      chance: 100.0
      give-block: false
      rewards:
        - 'tokens give %player% 1000'
  ```

  The block still counts towards blocks broken and towards the mine's reset, and it behaves the same when broken by an area enchant, a bomb or on a packet mine. Combine it with a low `chance` only on purpose: the rolls that come up unlucky then give the player nothing at all.
- `messages` are sent to the player instead of the `lucky_block_reward` message from the `messages` section. Leave them out and the generic message is used.
- Both forms can be mixed freely — a block written as a plain list keeps working exactly as before, which is the same as `chance: 100` with one always-granted reward.
- Use the **Bukkit material name** (e.g. `DIAMOND_BLOCK`, not `DIAMONDBLOCK`). An invalid or unsupported name is skipped with a clear console warning and does **not** stop your other lucky blocks from working.
- **Custom blocks work too.** A key may be a custom block id instead of a material name, using the same ids as your mine palettes and sell prices:

  ```yaml
  lucky-blocks:
    nexo:ruby_block:          # Nexo
      chance: 5.0
      rewards:
        - 'tokens give %player% 1000'
    oraxen:ruby_block:        # Oraxen
      chance: 5.0
      rewards:
        - 'tokens give %player% 1000'
    myitems:sapphire_ore:     # ItemsAdder — its own namespace:id, no plugin prefix
      chance: 2.5
      rewards:
        - 'gems give %player% 25'
  ```

  Custom ids are matched exactly, so two custom blocks built on the same vanilla base block no longer share a lucky-block entry. `%block%` resolves to the custom id.
- You can safely add or edit lucky blocks while the server is running — your changes are kept across restarts. Run `/xprison reload blocks` or restart the server to apply them.
- Chance is rolled per block mined, so AoE enchants roll each affected block separately. Keep `chance` low on block types that appear often in your mines.

### Top Blocks
Players can view the all-time mining leaderboard with `/blockstop`. How many players it lists is set
by `top_players_amount` in `blocks.yml`, and its layout is fully templated via `blocks-top-format`.

---

## Commands

```
/blocks [player]                              View blocks mined (own or another player)
/blockstop                                    View the blocks leaderboard
/blocksadmin <add|set|remove> <player> <n>    Edit a player's block count
```

**Aliases:** `/blocksa` for `/blocksadmin`. The aliases for `/blockstop` are configurable via
`blocks-top-command-aliases` in `blocks.yml`.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.blocks.admin` | Admin block management commands |
| `xprison.blocks.other` | View another player's block count |

---

## Other Settings

| Key | Default | Description |
|-----|---------|-------------|
| `blocks-command-cooldown` | `5` | Seconds a player must wait between `/blocks <player>` lookups |
| `top_players_amount` | `10` | How many players each leaderboard lists |
| `player_data_save_interval` | `10` | Minutes between block-count saves to the database |

---

## PlaceholderAPI

All of these resolve for offline players too.

| Placeholder | Returns |
|-------------|---------|
| `%xprison_blocks%` | Total blocks mined, comma-separated (`1,234,567`) |
| `%xprison_blocks_2%` | Same as above |
| `%xprison_blocks_1%` | Total blocks mined, raw number (`1234567`) |
| `%xprison_blocks_3%` | Total blocks mined, short format (`1.2M`) |

---

## Related Pages

- [block-rewards.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/block-rewards.yml)
- [blocks.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/blocks.yml)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
