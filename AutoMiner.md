# AutoMiner

The AutoMiner lets players earn mining income **while AFK** inside a designated region. Instead of just running fixed reward commands, the AutoMiner **simulates real mining**: every cycle it "mines" a number of blocks from the region's weighted block pool, prices them through your **AutoSell** prices, applies the player's **tier multiplier**, and deposits the result through the real **currency + enchants + multipliers** pipeline. Income therefore scales with the player's pickaxe, reward-multiplier enchants and active multipliers — not a flat payout.

Players upgrade the *quality* of their AutoMiner through tiers in the `/autominer` GUI, and spend **AutoMiner time** (a consumable) to keep it running.

---

## How it works

For a player to earn from the AutoMiner, **all** of the following must be true each cycle:

1. They are standing inside a configured AutoMiner region (a WorldGuard region).
2. They have **AutoMiner time** remaining (`time > 0`).
3. They are **holding a supported pickaxe**.

While those hold, the per-region task (runs every second) does this:

- Decrements the player's AutoMiner time by 1 second.
- Every `reward-period` seconds (defined by the player's **tier**), fires a **reward cycle**:
  1. Adds `blocks-per-cycle` to the pickaxe's broken-block counter (feeds Pickaxe Levels / lore).
  2. Picks `blocks-per-cycle` blocks at random from the region's weighted `blocks` pool.
  3. Prices them using the **AutoSell** sell prices.
  4. Multiplies the total by the tier's **reward-multiplier**.
  5. Deposits the income via the currency manager (cause: `MINING`), which lets reward-multiplier enchants and the Multipliers module apply.
  6. Adds the blocks and money to the player's lifetime **stats**.

If a region has no `blocks` pool (or `run-legacy-commands` is enabled), the region's legacy `rewards:` console commands run instead/as well — see [Legacy command rewards](#legacy-command-rewards).

---

## Enchant & multiplier interaction

> **Important:** the AutoMiner does **not** physically break blocks, so it does **not** run the full block-break enchant pipeline. Only value/multiplier effects apply.

| Effect | Applies during AutoMiner? |
|--------|---------------------------|
| **Reward-multiplier enchants** (e.g. Currency Merchant) | ✅ Yes — applied to the simulated income via the `MINING` deposit |
| **Global / rank / personal Multipliers** module | ✅ Yes — applied to the same deposit |
| **AutoSell prices** | ✅ Yes — the simulated blocks are valued at your AutoSell prices |
| **Pickaxe block counter / Pickaxe Levels** | ✅ Yes — `blocks-per-cycle` is added to the pickaxe each cycle |
| **Block-break proc enchants** (Explosive, Nuke, Layer, Laser Beam, Block Booster) | ❌ No |
| **Finder / payout enchants** (Token Finder, Prestige Finder, Salary, Charity, Blessing, Voucher/Robot Finder, Gang Value Finder, AutoSell/Backpack AutoSell enchant) | ❌ No |
| **Enchant prestige activations** | ❌ No — AFK AutoMiner time does not accrue activations |

This is intentional: an AFK AutoMiner does not detonate AOE enchants, clear the physical mine, or roll finder procs. It pays a **value-based simulation** instead. Communicate this to players who run Salary/Token-Finder pickaxes, since they will expect those to pay out and they will not.

---

## Tiers & upgrades

Each player has a **tier** (starts at the lowest defined tier). A tier defines:

| Property | Meaning |
|----------|---------|
| `blocks-per-cycle` | How many blocks are simulated each reward cycle |
| `reward-multiplier` | Flat multiplier applied to that cycle's simulated income |
| `reward-period` | Seconds between reward cycles (lower = faster) |
| `upgrade-cost` / `upgrade-currency` | Price (and currency) to upgrade **into** this tier |
| `display-name` / `icon` / `lore` | GUI presentation |

Players upgrade by clicking the **Upgrade** button in the `/autominer` GUI. The cost is charged in the configured currency; if a listener cancels the upgrade after payment, the cost is automatically refunded. The highest defined tier is the cap.

---

## The `/autominer` GUI

`/autominer` opens a fully configurable GUI (`gui:` section of `autominer.yml`) with:

- **Status** — time left, current tier, blocks/cycle, reward multiplier, cycle speed, whether you're in a region, and estimated income per cycle.
- **Statistics** — lifetime blocks mined and money earned.
- **Upgrade** — next tier preview + cost (or a "Max Tier" item when fully upgraded). Click to upgrade.
- **Close** button.

Every item's material, slot, name and lore are configurable, and the lore supports placeholders (see the [config page](https://github.com/Drawethree/X-Prison/wiki/autominer.yml)).

**Auto-refresh:** when `gui.auto-refresh` is `true` (default), the GUI re-renders itself while open so time left, estimated income and stats update live. The refresh interval **follows the player's tier `reward-period`** (i.e. it updates in step with each reward cycle) and is re-synced after an upgrade. Set `gui.auto-refresh: false` to disable.

### GUI placeholders

| Item | Placeholders |
|------|--------------|
| status | `%time_left%` `%tier%` `%blocks_per_cycle%` `%reward_multiplier%` `%reward_period%` `%in_region%` `%income_per_cycle%` |
| stats | `%blocks_mined%` `%money_earned%` |
| upgrade | `%next_tier%` `%next_blocks_per_cycle%` `%next_reward_multiplier%` `%next_reward_period%` `%upgrade_cost%` `%upgrade_currency%` |

---

## Lifetime stats & start/stop messages

The AutoMiner tracks two lifetime stats per player — **blocks mined** and **money earned** — shown in the GUI and persisted in the database. Admins can wipe them with `/aam resetstats`.

Two optional chat messages fire **once on transition** (not every cycle):

- `auto_miner_start` — when a player starts mining (enters a region with time + a supported pickaxe).
- `auto_miner_stop` — when a player stops mining for **any** reason: leaves the region, runs out of time, or unequips their pickaxe.

Leave either message empty in `autominer.yml` to disable it.

---

## Commands

### Player

```
/autominer        Open the AutoMiner GUI (status, stats, upgrade)
```

### Admin (`/adminautominer`, alias `/aam`)

```
/aam give <player> <time> <DAYS|HOURS|MINUTES|SECONDS>     Add AutoMiner time
/aam remove <player> <time> <DAYS|HOURS|MINUTES|SECONDS>   Remove AutoMiner time
/aam settier <player> <tier>                              Set a player's tier
/aam resetstats <player>                                  Reset a player's lifetime stats
```

> Time is granted in whole **time units** (e.g. `/aam give Steve 2 HOURS`), not raw seconds. The target must be online. Crates/votes can grant time by running `aam give %player% <n> <unit>` from console.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.autominer.admin` | Admin commands (`/aam` give/remove/settier/resetstats) |
| `xprison.autominer.info` | Use `/autominer` (open the GUI) |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_autominer_time%` | Time remaining, human-readable (e.g. `1h 23m 45s`) |
| `%xprison_autominer_tier%` | Current tier number (e.g. `3`) |
| `%xprison_autominer_tier_name%` | Current tier display name (coloured, e.g. `Tier III`) |
| `%xprison_autominer_blocks_mined%` | Lifetime blocks mined, comma-separated (e.g. `1,250,000`) |
| `%xprison_autominer_blocks_mined_formatted%` | Lifetime blocks mined, abbreviated (e.g. `1.25M`) |
| `%xprison_autominer_money_earned%` | Lifetime money earned, comma-separated (e.g. `4,250,000`) |
| `%xprison_autominer_money_earned_formatted%` | Lifetime money earned, abbreviated (e.g. `4.25M`) |

> All placeholders are available through both PlaceholderAPI and MVdWPlaceholderAPI.

---

## Storage

AutoMiner data is stored in the `UltraPrison_AutoMiner` table:

| Column | Type | Notes |
|--------|------|-------|
| `UUID` | varchar(36) | Primary key |
| `time` | int | Remaining AutoMiner time in seconds |
| `tier` | int | Current tier (default 1) |
| `blocks_mined` | bigint | Lifetime blocks mined (default 0) |
| `money_earned` | double | Lifetime money earned (default 0) |

**Migration is automatic.** On startup, servers upgrading from the old time-only AutoMiner have the `tier`, `blocks_mined` and `money_earned` columns added in place (H2 / SQLite / MySQL) — no data loss. Expired records are only purged when a player has run out of time **and** is still at tier 1 **and** has no lifetime blocks, so upgraded/earning players keep their progress even at 0 time.

---

## Legacy command rewards

The old AutoMiner ran fixed `rewards:` console commands per region. This still works for backwards compatibility:

- A region's `rewards:` commands run each cycle **if** `settings.run-legacy-commands: true`, **or** if the region has no `blocks` pool at all.
- `%player%` is replaced with the player's name in each command.

To migrate to the new simulated model, give each region a weighted `blocks:` pool and leave `run-legacy-commands: false`.

---

## Related Pages

- [autominer.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/autominer.yml)
- [AutoSell](https://github.com/Drawethree/X-Prison/wiki/AutoSell)
- [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants)
- [Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers)
- [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
- [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders)
