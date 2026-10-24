# PlaceholderAPI Placeholders

X-Prison provides PlaceholderAPI placeholders for all major modules. Use these in scoreboards, tab lists, chat formats, holograms, or any PAPI-compatible plugin.

Replace `[currency_name]` with the lowercase name of your currency (e.g. `tokens`, `gems`) and `[mine_name]` with the internal name of your mine.

Leaderboard placeholders take a position, so `%xprison_currency_tokens_top_1_name%` is the richest
player. They read from a snapshot refreshed in the background (see `leaderboard.cache-seconds` in
`currencies.yml`), so a hologram can safely ask for them every tick without touching the database.
A position nobody occupies yet returns the configured `unknown-player-name`.

---

## Plugin

| Placeholder | Description |
|-------------|-------------|
| `%xprison_prefix%` | The plugin prefix as configured in `config.yml` |

---

## Currency

| Placeholder | Description |
|-------------|-------------|
| `%xprison_currency_[currency_name]_display_name%` | Currency display name |
| `%xprison_currency_[currency_name]_prefix%` | Currency prefix |
| `%xprison_currency_[currency_name]_suffix%` | Currency suffix |
| `%xprison_currency_[currency_name]_bal%` | Player balance, formatted per currency config |
| `%xprison_currency_[currency_name]_bal_raw%` | Player balance, raw number |
| `%xprison_currency_[currency_name]_top_[n]_name%` | Name of the player in position `n` on that currency's leaderboard |
| `%xprison_currency_[currency_name]_top_[n]_amount%` | That player's balance, formatted per currency config |
| `%xprison_currency_[currency_name]_top_[n]_amount_raw%` | That player's balance, raw number |

---

## Blocks Mined

| Placeholder | Example Output | Description |
|-------------|---------------|-------------|
| `%xprison_blocks%` | `1,000,000` | Total blocks mined, comma-formatted (same as `blocks_2`) |
| `%xprison_blocks_1%` | `1000000` | Total blocks mined, raw number |
| `%xprison_blocks_2%` | `1,000,000` | Total blocks mined, comma-formatted |
| `%xprison_blocks_3%` | `1.0M` | Total blocks mined, abbreviated |

---

## Ranks

| Placeholder | Description |
|-------------|-------------|
| `%xprison_rank%` | Player's current rank prefix |
| `%xprison_rank_id%` | Player's current rank as a number |
| `%xprison_next_rank%` | Player's next rank |
| `%xprison_rankup_progress%` | Progress toward next rank or prestige as a percentage |
| `%xprison_rankup_progress_bar%` | Visual progress bar toward next rank or prestige |
| `%xprison_next_rank_cost%` | Cost of the next rank (or next prestige if max rank), formatted (e.g. `1,000.00`) |
| `%xprison_next_rank_cost_formatted%` | Cost of the next rank, abbreviated (e.g. `1.0k`) |
| `%xprison_next_rank_cost_raw%` | Cost of the next rank, raw unformatted number |
| `%xprison_next_rank_base_cost%` | Cost of the next rank before rank cost scaling |
| `%xprison_rank_cost_multiplier%` | Rank cost multiplier from the player's prestige/rebirth (`1` when scaling is off) |

---

## Prestiges

| Placeholder | Description |
|-------------|-------------|
| `%xprison_prestige%` | Player's current prestige prefix |
| `%xprison_prestige_id%` | Player's prestige level as a number |
| `%xprison_prestige_id_formatted%` | Player's prestige level shortened with the `number-format.suffixes` from `config.yml` (`1,000,000` becomes `1.0M`) |
| `%xprison_prestige_progress%` | Progress toward the next prestige as a percentage (e.g. `42%`) |
| `%xprison_prestige_progress_bar%` | Visual progress bar toward the next prestige |

---

## Rebirths

| Placeholder | Description |
|-------------|-------------|
| `%xprison_rebirth%` | Player's current rebirth prefix |
| `%xprison_rebirth_id%` | Player's current rebirth as a number (`0` if none) |
| `%xprison_rebirth_id_formatted%` | Same, shortened with the `number-format.suffixes` from `config.yml` |

---

## Multipliers

| Placeholder | Description |
|-------------|-------------|
| `%xprison_multiplier_player_[currency]%` | Combined personal + rank multiplier for a currency |
| `%xprison_multiplier_global_[currency]%` | Active global multiplier for a currency (`0.0` if inactive) |
| `%xprison_multiplier_total_[currency]%` | Final combined multiplier (global × player × rank) |

---

## Pickaxe Levels

| Placeholder | Description |
|-------------|-------------|
| `%xprison_pickaxe_level%` | Current pickaxe level (numeric) of the held pickaxe |
| `%xprison_pickaxe_progress%` | Progress bar for the pickaxe level of the currently held pickaxe |
| `%xprison_pickaxe_exp%` | Current XP stored on the held pickaxe |
| `%xprison_pickaxe_exp_required%` | XP the next level requires (`∞` at the last level) |

---

## Pickaxe Quality

Resolved from the pickaxe the player is holding, falling back to the first pickaxe in their inventory.

| Placeholder | Description |
|-------------|-------------|
| `%xprison_pickaxe_quality%` | Current quality tier (numeric) of the pickaxe |
| `%xprison_pickaxe_quality_name%` | Display name of the current quality tier |
| `%xprison_pickaxe_quality_max%` | Highest configured quality tier |
| `%xprison_pickaxe_quality_multiplier_[currency]%` | The tier's multiplier for that currency, e.g. `%xprison_pickaxe_quality_multiplier_tokens%` |

---

## Enchants

Resolved from the pickaxe the player is currently holding. Replace `[enchant]` with an enchant's
`rawName` (e.g. `explosive`, `fortune`, `tokenfinder`), and `[currency]` with a currency id from
`currencies.yml` (e.g. `tokens`, `gems`, `money`).

| Placeholder | Description |
|-------------|-------------|
| `%xprison_pickaxe_value%` | Everything spent on the held pickaxe's enchants, grouped per currency and formatted — e.g. `✪1.24M Tokens, ✧45.3k Gems` |
| `%xprison_pickaxe_value_[currency]%` | Only that currency's share, formatted with its own `prefix`/`suffix`/`format` from `currencies.yml` |
| `%xprison_pickaxe_value_[currency]_raw%` | Only that currency's share, as plain unformatted digits |
| `%xprison_enchant_level_[enchant]%` | The held pickaxe's level of that enchant (`0` if not applied) |
| `%xprison_enchant_prestige_[enchant]%` | The enchant's prestige level on the held pickaxe |
| `%xprison_enchant_activations_[enchant]%` | How many times that enchant has triggered on the held pickaxe |
| `%xprison_enchant_max_[enchant]%` | The enchant's maximum level (`∞` if unlimited) |

---

## Auto-Miner

| Placeholder | Description |
|-------------|-------------|
| `%xprison_autominer_time%` | Remaining auto-miner time for the player |
| `%xprison_autominer_tier%` | Current AutoMiner tier number |
| `%xprison_autominer_tier_name%` | Current AutoMiner tier display name (coloured) |
| `%xprison_autominer_blocks_mined%` | Lifetime blocks mined by the AutoMiner (comma-separated) |
| `%xprison_autominer_blocks_mined_formatted%` | Lifetime blocks mined, abbreviated (e.g. `1.25M`) |
| `%xprison_autominer_money_earned%` | Lifetime money earned by the AutoMiner (comma-separated) |
| `%xprison_autominer_money_earned_formatted%` | Lifetime money earned, abbreviated (e.g. `4.25M`) |

---

## Gangs

| Placeholder | Description |
|-------------|-------------|
| `%xprison_gang_name%` | Name of the player's gang, formatted by `placeholders.gang-in-gang` / `gang-without` in `gangs.yml` and returned as legacy colour codes (`%xprison_gang%` is an alias) |
| `%xprison_gang_value%` | Total value of the player's gang |
| `%xprison_gang_has_gang%` | `Yes` if the player is in a gang, `No` otherwise |
| `%xprison_gang_is_leader%` | `Yes` if the player is the gang leader, `No` otherwise |
| `%xprison_gang_leader_name%` | Name of the gang leader (empty if player has no gang) |
| `%xprison_gang_members_amount%` | Total number of gang members (empty if player has no gang) |
| `%xprison_gang_members_online%` | Number of online gang members (empty if player has no gang) |

---

## Mines

| Placeholder | Example | Description |
|-------------|---------|-------------|
| `%xprison_mine_[mine_name]_blocks_left%` | `4820` | Blocks remaining in the mine |
| `%xprison_mine_[mine_name]_blocks_left_percentage%` | `48.2` | Percentage of blocks remaining (no `%` sign) |
| `%xprison_mine_[mine_name]_reset_time%` | `1h 30m 50s` | Formatted time until next mine reset |

---

## Battle Pass

| Placeholder | Description |
|-------------|-------------|
| `%xprison_battlepass_tier%` | Player's current tier |
| `%xprison_battlepass_max_tier%` | Highest tier in the current season |
| `%xprison_battlepass_xp%` | Player's total season XP (comma-formatted) |
| `%xprison_battlepass_xp_next%` | XP remaining until the next tier |
| `%xprison_battlepass_premium%` | `Yes` if the player has premium, `No` otherwise |
| `%xprison_battlepass_season%` | Current season display name |
| `%xprison_battlepass_booster%` | The player's effective XP booster (global × personal), e.g. `2` or `1.5` |
| `%xprison_battlepass_booster_time%` | Time left on whichever booster ends last, empty when none is running |

---

## Quests

| Placeholder | Description |
|-------------|-------------|
| `%xprison_quests_active%` | Number of quests currently active for the player |
| `%xprison_quests_completed%` | Number of active quests the player has completed |
| `%xprison_quests_unclaimed%` | Number of completed quests not yet claimed |
| `%xprison_quests_daily_reset%` | Time until the daily quests rotate (e.g. `5h 12m 3s`) |
| `%xprison_quests_weekly_reset%` | Time until the weekly quests rotate |

---

## Daily Rewards

| Placeholder | Description |
|-------------|-------------|
| `%xprison_dailyrewards_streak%` | Player's current daily streak |
| `%xprison_dailyrewards_longest_streak%` | Player's longest-ever streak |
| `%xprison_dailyrewards_total%` | Total daily rewards claimed |
| `%xprison_dailyrewards_can_claim%` | `Yes` if a reward is available today, `No` otherwise |

---

## Leaderboards

*Since 2026.3.12.0.* Board ids are listed on the [Leaderboards](https://github.com/Drawethree/X-Prison/wiki/Leaderboards) page (`currency_tokens`, `blocks`, `prestiges`, `gangs`, ...).

| Placeholder | Description |
|-------------|-------------|
| `%xprison_lb_<board>_<position>_name%` | Who holds that position, e.g. `%xprison_lb_currency_tokens_1_name%` |
| `%xprison_lb_<board>_<position>_value%` | The formatted value at that position |
| `%xprison_lb_<board>_<position>_value_raw%` | The plain number at that position |
| `%xprison_lb_<board>_position%` | The viewing player's own position, e.g. `#3` |

---

## Boosters

*Since 2026.3.13.0.* `<target>` is a currency name or `battlepass-xp`.

| Placeholder | Description |
|-------------|-------------|
| `%xprison_booster_<target>_multiplier%` | The running booster's multiplier, `1` if none |
| `%xprison_booster_<target>_time_left%` | Time left on the running booster, empty if none |
| `%xprison_booster_<target>_queued%` | Boosters waiting after the running one |

---

## Season

*Since 2026.3.14.0.* From the `season:` block in `config.yml`.

| Placeholder | Description |
|-------------|-------------|
| `%xprison_season_id%` | `season.id` |
| `%xprison_season_name%` | `season.name` |
| `%xprison_season_start%` | `season.start-date` |
