# PlaceholderAPI Placeholders

X-Prison provides PlaceholderAPI placeholders for all major modules. Use these in scoreboards, tab lists, chat formats, holograms, or any PAPI-compatible plugin.

Replace `[currency_name]` with the lowercase name of your currency (e.g. `tokens`, `gems`) and `[mine_name]` with the internal name of your mine.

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
| `%xprison_next_rank%` | Player's next rank |
| `%xprison_rankup_progress%` | Progress toward next rank or prestige as a percentage |
| `%xprison_rankup_progress_bar%` | Visual progress bar toward next rank or prestige |
| `%xprison_next_rank_cost%` | Cost of the next rank (or next prestige if max rank), formatted (e.g. `1,000.00`) |
| `%xprison_next_rank_cost_formatted%` | Cost of the next rank, abbreviated (e.g. `1.0k`) |
| `%xprison_next_rank_cost_raw%` | Cost of the next rank, raw unformatted number |

---

## Prestiges

| Placeholder | Description |
|-------------|-------------|
| `%xprison_prestige%` | Player's current prestige prefix |
| `%xprison_prestige_id%` | Player's prestige level as a number |

---

## Rebirths

| Placeholder | Description |
|-------------|-------------|
| `%xprison_rebirth%` | Player's current rebirth prefix |

---

## Multipliers

| Placeholder | Description |
|-------------|-------------|
| `%xprison_multiplier_player_[currency]%` | Player's active personal multiplier for a currency |
| `%xprison_multiplier_global_[currency]%` | Active global multiplier for a currency |

---

## Pickaxe Levels

| Placeholder | Description |
|-------------|-------------|
| `%xprison_pickaxe_level%` | Current pickaxe level (numeric) of the held pickaxe |
| `%xprison_pickaxe_progress%` | Progress bar for the pickaxe level of the currently held pickaxe |

---

## Auto-Miner

| Placeholder | Description |
|-------------|-------------|
| `%xprison_autominer_time%` | Remaining auto-miner time for the player |

---

## Gangs

| Placeholder | Description |
|-------------|-------------|
| `%xprison_gang_name%` | Name of the player's gang |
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
