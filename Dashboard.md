# Dashboard Addon

The Dashboard addon is an optional premium add-on for X-Prison that provides a full-featured web admin panel accessible from any browser. The HTTP server runs embedded inside your Minecraft server process — no external hosting, no reverse proxy, no additional software required.

---

## What changed in 1.6.0

A presentation and correctness pass over the whole panel. No features were removed and nothing
about accounts, permissions or settings changed.

- **Every toggle on Settings and Progression was missing.** 24 switches — the item migrator,
  welcome-back, the menu options, file logging, history retention and the three automation
  settings — were drawn by a component the panel could not build, so the row never appeared at
  all. The settings themselves were fine; there was simply no way to reach them from the panel.
- **Number settings were being submitted as text** in 44 fields — logging sizes and intervals,
  retention days, HUD ticks, bomb radius and delay, multiplier values, auto-rankup intervals.
- **An expired session left the username, role and permissions in the browser** after clearing the
  token. The whole session is dropped now, and the login page says the session expired.
- **The audit log's "All actions" filter could not be selected.**
- **The browser tab icon never loaded** — the request fell through to the app shell.
- **Every MiniMessage field previews what it will look like.** Around sixty of them: prefixes, item
  names, lore, chat messages, HUD and summary lines, ladder and tier display names, and the
  currency prefix and suffix, which preview together as the chip they form. Lists preview as the
  stack of lines they become. The field keeps showing the raw tags — those are what you edit —
  and fields holding console commands are deliberately not previewed.
- **Give Bomb is a tab on the Bombs page**, not a second sidebar entry for the same feature. The
  old address redirects.
- **Demo mode fills in both credentials** on the login page, not just the username. They are only
  sent while demo mode is on; `config.yml` warns that the demo password becomes public.
- Pages that fail to load now say so and offer a retry, instead of sitting on a placeholder.
- Each page names itself in the tab; a mistyped address gets a real not-found page; opening a page
  your account cannot see explains why; and a page that fails to render no longer blanks the panel.
- Light mode was fixed in the many places where status colours were dark-mode shades.
- One set of components now draws every control, so spacing, focus rings and disabled states match
  everywhere. The gang detail panel is a real drawer, with focus handling and Escape.
- Only the sign-in and dashboard screens download up front; every other page arrives when opened.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | `2026.3.7.0` or newer — on an older core the addon still loads with a startup warning, but **Config Health** and the per-player automation toggles report themselves as unavailable, because the APIs they read were added in that release |
| **Java 17+** | Required |
| **Paper / Spigot** | 1.13 – latest |

---

## Installation

1. Download `X-Prison-Dashboard-*.jar` from your purchase platform.
2. Place the JAR inside `plugins/X-Prison/addons/`.
3. Restart the server (do not use `/reload`).
4. The addon starts and prints a line to the console:
   ```
   [Dashboard] Dashboard started on port 8085 — navigate to http://<server-ip>:8085
   ```
5. Open that URL in your browser and log in with the credentials configured below.

> **Firewall:** Make sure port `8085` (or whichever port you configure) is open for inbound TCP connections if you want to access the panel from outside the server machine.

---

## Configuration

The addon generates its own config file at `plugins/X-Prison/addons/Dashboard/config.yml`:

```yaml
port: 8085

# Network interface the panel listens on.
#   ""          - every interface, reachable from anywhere that can route to this machine
#   127.0.0.1   - this machine only; use with a reverse proxy in front for HTTPS
#   10.0.0.5    - one specific interface, e.g. a private LAN address
# The panel speaks plain HTTP. Leaving this empty on a public server exposes an admin login
# to the internet unencrypted; put HTTPS in front of it, or bind it somewhere private.
host: ""

# Superuser account created on first start.
# The plain-text password is hashed with bcrypt and the hash is stored in the addon database.
superuser:
  username: admin
  password: changeme

jwt:
  # Leave blank to auto-generate a random secret on first start (recommended).
  secret: ""
  expiry-hours: 24

cors:
  # Restrict to your panel domain in production.
  # Use "*" only in development or behind an authenticated proxy.
  allowed-origins: "*"

# Read-only account for letting people try the panel. While this is on, its username and
# password are shown on the login page and filled in for the visitor - that is the point of it,
# so do not reuse a password here that means anything anywhere else.
demo:
  enabled: false
  username: demo
  password: demo
```

| Option | Default | Description |
|---|---|---|
| `port` | `8085` | TCP port the HTTP server binds to |
| `host` | `""` (all interfaces) | Network interface to bind. Set `127.0.0.1` to reach it only through a reverse proxy. Changing it needs a restart |
| `superuser.username` | `admin` | Superuser login username |
| `superuser.password` | `changeme` | Superuser login password (stored as bcrypt hash after first start) |
| `jwt.secret` | _(auto)_ | Leave blank — a random secret is generated on first start |
| `jwt.expiry-hours` | `24` | How long a login session remains valid |
| `cors.allowed-origins` | `*` | Restrict CORS to a specific domain in production |
| `demo.enabled` | `false` | Offer the read-only demo account on the login screen. Its username and password are shown there while this is on |
| `demo.username` | `demo` | Username of the auto-created demo account |
| `demo.password` | `demo` | Password of the demo account (stored as bcrypt hash) |

> **Changing the superuser password:** Edit `superuser.password` in `config.yml`, delete the addon's SQLite database file (`Dashboard.db` in the same folder), then restart the server. The new password will be hashed and stored on startup.

---

## Interface & Navigation

The dashboard uses a clean, dark-first "control panel" layout, with a light mode also available (toggle in the top bar — your choice is remembered between sessions).

**Sidebar** — grouped into labelled sections for quick scanning:

| Group | Pages |
|---|---|
| Overview | Dashboard |
| Players | Players, Leaderboards, Gangs, Progression |
| Economy | Currencies, Global Multipliers, Sell Prices, Block Rewards |
| Gameplay | Mines, Auto Miner, Pickaxe Creator, Bombs, Live Mining |
| Engagement | Quests, Battle Pass, Daily Rewards, Milestones |
| Server | Settings, Modules, Addons, Config Health, Logs, Staff Manager |
| Danger | Audit Log, Danger Zone |

Only the pages your account has permission to see are shown, and empty groups are hidden automatically. A page whose X-Prison module is disabled appears with a lock icon and a "Module disabled" tooltip.

**Collapsible groups** — click any group heading to fold it away. Your choice is remembered per browser, so the sidebar keeps the shape you left it in between visits.

**Top bar** — a slim bar across the top of every page holds:
- The **theme toggle** (dark / light)
- A **user menu** (your account name) with **Change Credentials**, **Security** (two-factor authentication — hidden for demo accounts), and **Logout**

On mobile and tablet the sidebar collapses into a slide-out drawer opened from the hamburger icon in the top bar.

**Accessibility** — dialogs, menus, tabs, and toggles are fully keyboard-navigable with screen-reader labels, and the dashboard automatically minimises animations when your operating system's "reduce motion" setting is enabled.

---

## Pages

The sidebar shows only the pages the logged-in account has permission to access. Pages whose X-Prison module is disabled display a "Module Disabled" label in the nav and a contextual notice inside the view.

**Colours are rendered, not printed.** Anything the plugin owns and the panel only displays — rank,
prestige and rebirth prefixes, currency names and chips, gang member ranks, tier names — is rendered
as MiniMessage, the same way the server renders it in-game. Fields you can *edit* deliberately show
the raw tags instead, with a live preview beside them, because a config editor has to let you change
the tags.

**Long lists are paginated.** Battle Pass tiers, Pickaxe Levels, Sell Prices, the progression
ladders, Quests, Milestones and Block Rewards page 25 rows at a time.

---

### Dashboard (Home)

The landing page shows a live overview of your server:

**Stat cards (top row)**
- **Online Players** — current count vs. max capacity
- **Mine Count** — total configured mines
- **Active Multipliers** — count of currencies with an active global multiplier
- **TPS** — colour-coded: green (≥ 18), yellow (≥ 15), red (< 15); includes RAM bar (green < 65 %, yellow 65–85 %, red > 85 %)

**Active Multipliers list**
- Currency display name with prefix/suffix chips
- Multiplier value (×X.XX)
- Expiry timestamp (or "Permanent" if no duration was set)

**Online Players list**
- Player Minecraft head avatar (from minotar.net)
- Player name — click to open the Player Detail page
- Rank and prestige prefix labels
- Live green-pulse online indicator
- Shows up to 20 players; auto-refreshes every 3 seconds and updates instantly on join/quit via SSE

**Live Activity**

A running feed of what is happening on the server right now — rank-ups, prestiges, rebirths, pickaxe
level-ups, pickaxe quality upgrades, battle pass tiers, quest completions, and gangs being created or
disbanded. Each entry links to the player it concerns and is timestamped as it arrives.

The feed is driven entirely by [SSE](#real-time-events-sse), so entries appear the moment the event
fires rather than on the next refresh. It holds the most recent 40 entries and can be cleared at any
time. **Events are permission-filtered server-side**, so an account only ever sees activity for data
it is allowed to read — a staff member without `GANGS_VIEW` never receives gang events at all.

**Server Info**
- Server name and version string

---

### Players

Search and browse all players who have ever joined the server.

**Player table columns**
| Column | Visibility | Description |
|---|---|---|
| Player | Always | Avatar + name |
| Status | Hidden on mobile | Online/Offline badge; if online and mining, shows current mine name |
| Rank | Hidden < md | Rank ID |
| Prestige | Hidden < lg | Prestige ID |
| Rebirth | Hidden < lg | Rebirth ID |
| Last Seen | Hidden < sm | Date and time of last login |
| View | Always | Link to Player Detail page |

- Search by player name (debounced 300 ms)
- Pagination: 20 players per page
- Online/offline status updates in real time via SSE (player join/quit events)

---

### Player Detail

Full per-player management page, reached by clicking any player in the Players list or any player name across the dashboard.

**Header**
- Player avatar, name, and UUID
- Online / Offline status badge
- **Message** button (online players only) — opens a modal to send a coloured `[Admin] <message>` directly to the player in-game; supports Minecraft colour codes (`&0`–`&f`, `&k`–`&r`) with a live preview; max 500 characters
- **Kick** button (online players only) — opens a modal with a reason input (default: "Kicked by admin")

**Tab 1: Progression**
| Field | Notes |
|---|---|
| Rank | Current rank ID and display prefix; **Edit** button to set a new rank |
| Prestige | Current prestige ID and display prefix; **Edit** button |
| Rebirth | Current rebirth ID and display prefix; **Edit** button |
| Gang | Gang name (clickable) and gang value, if the player is in a gang |

Clicking **Edit** opens a modal with a dropdown of all configured ranks / prestiges / rebirths showing each ID and its display prefix — no need to look up numeric IDs. Selecting an option and saving applies the change immediately for both online and offline players. If unlimited prestiges are enabled, a free-text number field is shown instead of a dropdown.

**Automation** *(same tab)*

The player's own **Auto Rankup**, **Auto Prestige** and **Auto Rebirth** choices — the switches they
set for themselves in `/toggles`. Unlike the pickaxe tab, these work **whether or not the player is
online**: the values live in the `XPrison_PlayerPreferences` table, not on an item.

Each switch shows the permission node that gates it in-game, so you can see at a glance why a player
might not have the option. A feature that is turned **off server-wide** says so plainly instead of
looking broken — the server switch in [`ranks.yml`](https://github.com/Drawethree/X-Prison/wiki/ranks.yml),
[`prestiges.yml`](https://github.com/Drawethree/X-Prison/wiki/prestiges.yml) or
[`rebirths.yml`](https://github.com/Drawethree/X-Prison/wiki/rebirths.yml) decides whether the feature
*exists*, and this decides whether it *applies to that player*.

> Requires X-Prison `2026.3.7.0` or newer. On an older core the card explains that instead of showing
> switches that would not save.

**Tab 2: Currencies**
- One row per configured currency showing display name, prefix/suffix labels, and current formatted balance
- **Edit** button per currency — opens a modal with Set / Add / Remove options and an amount input
- Currency edits work for both online and offline players

**Tab 3: Multipliers** *(online players only)*
- Grid of cards, one per configured currency
- Each card shows: current multiplier value (×X.XX), Active/Inactive badge, expiry time
- Expand a card to set a new personal multiplier: value, duration, and unit (MINUTES / HOURS / DAYS); or reset it
- A separate "Rank Multiplier" row shows the multiplier applied by the player's rank permission node
- Tab is hidden and shows a notice if the player is offline

**Tab: Pickaxe**

Everything stored on the player's pickaxe item, which means this tab is **only available while the player is online** — an offline player shows an explanation rather than a misleading tier of 0.

Players commonly carry more than one pickaxe. The tab lists **every** X-Prison pickaxe in the inventory with its slot, level, quality tier and material, marks which one is currently held, and lets you choose which to act on.

| Section | Notes |
|---|---|
| **Quality** | Current tier with its display name and currency multipliers, and the cost of the next tier. Set a tier directly *(requires `PLAYERS_MANAGE`)* |
| **Skin** | The applied skin with its custom model data. Apply a different skin or clear it |
| **In-game settings** | Virtual block breaking, enchant animations, and any enchants the player has muted — **read-only**, see below |
| **Auto Sell** | Toggle the player's auto-sell on or off (online players only) |

> The in-game settings are read-only by design. They are the player's own choices from the pickaxe menu, and X-Prison's API exposes no way to write them — the panel reports them rather than pretending it can change them.

**Tab 4: Auto Miner**
- Shows the player's remaining Auto Miner time, current tier, and lifetime stats (blocks mined & money earned); estimated income per cycle is shown while the player is online
- **Manage** controls: add/set Auto Miner time (seconds / minutes / hours / days), set the tier, and reset lifetime stats
- Works for both online and offline players; every change is audit-logged
- Requires the `AUTOMINER_MANAGE` permission to edit

**Tab 5: Quests**
- The player's current quests with live progress and target (including the **effective scaled target**)
- **Reroll daily** / **Reroll weekly** to hand the player a fresh rotation, and **Reset all** to wipe their quest progress & claims
- Requires `QUESTS_MANAGE`; works for offline players

**Tab 6: Battle Pass**
- The player's current season tier and XP, with a control to set their XP (the tier is recomputed automatically)
- Requires `BATTLEPASS_MANAGE`; works for offline players

**Tab 7: Daily Rewards**
- The player's current streak, longest streak and total claims, with controls to set or reset them
- Requires `DAILYREWARDS_MANAGE`; works for offline players

**Tab 8: History**
- Paginated log of all changes made to this player through the dashboard
- Filter by module (all, ranks, prestiges, rebirths, currencies, …)
- Works for offline players

---

### Mines

*(Requires the `mines` module to be enabled)*

Expandable card list — one card per configured mine.

**Card header (always visible)**
- Mine name
- Fill-% progress bar with numeric label
- Current / total block count (hidden < md)
- Player count (hidden < lg)
- Resetting / Idle status badge
- **Reset** button (requires `MINES_RESET` permission)
- Expand chevron (requires `MINES_MANAGE` permission)

**Expanded card — Block Palette** *(requires `MINES_MANAGE`)*
- Stacked colour bar chart showing current block distribution
- Editable table: block icon (fetched from Minecraft assets CDN), material name input (e.g. `DIAMOND_ORE` or `namespace:id` for ItemsAdder), percentage input (0–100, step 0.1), delete row button
- **Add block** button
- Total % indicator: green when exactly 100 %, yellow when under, red when over
- **Save Palette** button — validates total then applies the new palette live

**Expanded card — Mine Effects** *(requires `MINES_MANAGE`)*
- Add / remove potion effects applied to players inside the mine
- Supported effects: SPEED, HASTE, SLOWNESS, MINING_FATIGUE, STRENGTH, JUMP_BOOST, NAUSEA, REGENERATION, RESISTANCE, FIRE_RESISTANCE, WATER_BREATHING, INVISIBILITY, BLINDNESS, NIGHT_VISION, HUNGER, WEAKNESS, ABSORPTION, SATURATION, GLOWING, LEVITATION, LUCK, BAD_LUCK
- Per-effect: effect type dropdown, amplifier level (1–10)
- **Save Effects** button

**Expanded card — Reset Type** *(requires `MINES_MANAGE`)*
- Toggle between `INSTANT` and `GRADUAL` — takes effect immediately on click

**Expanded card — Mine Settings** *(requires `MINES_MANAGE`)*
- **Rename** the mine
- **Reset interval** in seconds
- **Delete mine** — the button stays disabled until you type the mine's name, since deleting shares a permission with far less destructive edits

> **Renaming detaches the mine's sell region.** AutoSell sell regions are keyed by mine name and there is no way to rename one alongside the mine, so a renamed mine will no longer match its region. Recreate the region under the new name on the [Sell Prices](#sell-prices) page afterwards.

Mine data refreshes in real time when a reset completes via SSE.

---

### Block Rewards

*(Requires the `blocks` module to be enabled)*

Configure block-milestone rewards without editing `block-rewards.yml` by hand.

**Rewards table**
- All configured milestones sorted in ascending order by block threshold
- Columns: Blocks Required, Message (MiniMessage format), Command count badge, Edit / Delete buttons
- **Edit** (inline expansion): message input (MiniMessage), per-command text inputs with add / remove rows; **Save** / **Cancel** buttons. Block count is read-only in edit mode
- **Delete**: removes the milestone immediately — no confirmation step

**Add Reward form** (bottom of the table)
- Blocks Required input
- Message input (MiniMessage)
- Commands input (add rows as needed)
- **Add Reward** button

Changes are written to `block-rewards.yml` on disk and the in-memory reward map is reloaded instantly — no server restart required.

---

### Leaderboards

Top-N leaderboard tables for all progression types and currencies.

**Tab bar**
- **Rank** — highest rank reached
- **Prestige** — highest prestige reached
- **Rebirth** — highest rebirth reached
- **Pickaxe Level** — highest pickaxe level
- **Gangs** — gangs ranked by total gang value
- **Auto Miner Time** — remaining Auto Miner time, shown as a duration
- One tab per configured currency (labelled with display name, prefix, and suffix)

> The **Pickaxe Level** board ranks **online players only** — pickaxe level is stored on the pickaxe item, so it cannot be read for a player who is offline. The **Gangs** board lists gangs rather than players, so those rows have no avatar or player link.

**Controls**
- **Show N entries** dropdown: 10, 25, 50, 100
- Last-updated counter (live seconds ticker)
- Manual **Refresh** button

**Table**
- Position: #1 gold, #2 silver, #3 bronze, remaining grey
- Player Minecraft head avatar and name (clickable link to Player Detail)
- Value: rank/prestige/rebirth ID, or formatted currency balance

Auto-refreshes every 60 seconds.

---

### Auto Miner

*(Requires the `autominer` module to be enabled)*

A read-only overview of your Auto Miner configuration. Editing regions and tiers is done in `autominer.yml`; per-player Auto Miner data is managed on the **Player Detail → Auto Miner** tab.

**Upgrade Tiers**
- A card per configured tier showing its icon and display name, blocks per cycle, reward multiplier, cycle speed, and the upgrade cost / currency (the first tier is marked as the starting tier)

**Regions**
- A card per Auto Miner region showing its world and the weighted block pool it mines
- A stacked composition bar plus a per-block list with each block's icon, name, and percentage of the pool
- Regions with no block pool (legacy command rewards) are marked with a "Legacy commands" badge

Requires the `AUTOMINER_VIEW` permission.

---

### Pickaxe Creator

*(Requires the `enchants` module to be enabled)*

Build a fully-enchanted X-Prison pickaxe and give it to any online player — no commands or manual `/enchant` grinding.

**Configure Pickaxe**
- Choose the target player and the base pickaxe material
- Optional custom display name

**Enchantments**
- Every X-Prison enchantment is listed with its maximum level; set the level for each one you want applied
- The assembled pickaxe (with all chosen enchants and levels) is handed to the player in-game

Requires the `GIVE_PICKAXE` permission.

---

### Gangs

*(Requires the `gangs` module to be enabled)*

**Gang table**
- Columns: Position, Gang Name (with icon), Owner (hidden < sm), Member Count (hidden < sm), Gang Value, Details button
- Search by gang name (debounced 300 ms)
- Pagination: 20 per page

**Gang Detail drawer** (slide-out from the right)
- Gang name header
- Owner name
- Formatted gang value
- Member list: online-status indicator, player avatar, name (link to Player Detail), rank prefix, owner badge
- Pending invites section (shown when invites are present)

**Manage** *(requires `GANGS_MANAGE`)*
- **Gang value** — set an absolute value or add a delta
- **Kick member** — a Kick button on each member row; the owner cannot be kicked, transfer ownership first
- **Transfer ownership** — pick any current member as the new owner
- **Disband Gang** — requires typing the gang name to confirm

Every action is audit-logged.

---

### Global Multipliers

*(Requires the `multipliers` module to be enabled)*

Set server-wide earn multipliers per currency.

**Cards grid** — one card per configured currency
- Currency display name with prefix/suffix chips
- Current multiplier value (×X.XX)
- Active / Inactive badge
- End time (if not permanent)
- **Edit** toggle to expand the management form

**Edit mode (expanded card)**
- Action: **Set** / **Add** / **Reset** buttons
- Multiplier value input (for Set / Add)
- Duration input + unit selector — MINUTES / HOURS / DAYS (for Set / Add)
  - **Set**: replaces any existing multiplier
  - **Add**: extends an existing active multiplier's value and duration instead of discarding it
  - **Reset**: clears the multiplier immediately
- **Apply** button

---

### Sell Prices

*(Requires the `autosell` module to be enabled)*

Manage auto-sell block prices without editing `autosell.yml`.

**Global tab**
- Table: block icon, block ID (monospace), price, Edit / Delete actions
- Inline price editing
- Add new entry at the bottom of the table
- "No global sell prices configured" empty state

**Regions tab**
- Collapsible accordion sections per WorldGuard region — shows region ID, world, and required-permission badge
- Each region has the same table and add-row controls as the global tab

**Auto Smelt tab**

The `auto-smelt` map from [`autosell.yml`](https://github.com/Drawethree/X-Prison/wiki/autosell.yml) —
each row turns one mined block into its smelted form before it reaches the player's inventory, chosen
with the same block picker. Toggling the feature off clears the loaded mappings without deleting the
rows.

> Since X-Prison `2026.3.2.5` this applies to **every** drop a miner collects, including blocks broken
> by area enchants and by Bombs — not just hand-mined blocks. It never changes AutoSell earnings: sold
> blocks are priced by block type and never become items, so only players who collect their drops are
> affected.

Both price tabs include a **block picker** combobox with Minecraft item icons to select block IDs accurately. If ItemsAdder is installed, custom block IDs (`namespace:id`) are included in the picker.

---

### Currencies

*(Requires the `currencies` module to be enabled)*

Manage X-Prison currencies live without editing `currencies.yml`.

**Currencies table columns**
| Column | Description |
|---|---|
| Name | Internal name (monospace); shows `[External]` badge if backed by a third-party currency handler |
| Display Name | Formatted display name |
| Prefix / Suffix | Colour chips |
| Starting Amount | Balance new players start with |
| Max Amount | Balance cap (or unlimited) |
| Physical Item | Checkmark icon if a withdraw item is configured |
| Edit / Delete | Disabled for external-handler currencies |

**Edit row** (inline accordion expansion)
- Display Name, Format Pattern (e.g. `#,##0.##`), Prefix, Suffix
- Starting Amount, Max Amount
- **Short format** toggle (abbreviates large numbers: 1M, 1B, …)
- **Trim trailing zeros** toggle
- **Has Physical Item** toggle — when enabled, reveals:
  - Material input (e.g. `PAPER`)
  - Custom Model Data (integer)
  - Item Name input (supports `%amount%` placeholder)
  - Lore textarea
- **Save** / **Cancel** buttons

**Create Currency modal**
- Internal name (forced to lowercase alphanumeric + underscore)
- All the same fields as the edit form
- **Create** button

**Delete confirmation modal**
- Displays the currency name
- Warning: "Currency balances in the database are not removed"
- Requires typing the currency name to unlock the **Delete** button

**Leaderboard settings**

Below the table, the settings behind `/<currency> top` (added in X-Prison `2026.3.6.0`). They apply to
**every** currency, including ones you have added yourself:

| Setting | Description |
|---|---|
| Players per page | How many players one page of the leaderboard shows |
| Max pages | How far back players can page — higher values mean heavier database queries |
| Cache (seconds) | How long results are cached, so a busy server cannot hammer the database |
| Unknown player name | Shown when a UUID on the leaderboard has never been seen on this server |
| Format | The full message, line by line. A `{FOR_EACH_PLAYER}` line is repeated per entry |

Placeholders: `%currency%`, `%currency_name%`, `%page%` anywhere, plus `%position%`, `%player%`,
`%amount%` and `%amount_raw%` on a `{FOR_EACH_PLAYER}` line.

Changes are applied live (in-memory registry updated immediately) and persisted to `currencies.yml`.

---

### Quests

*(Requires the `quests` module to be enabled)*

A full visual editor for `quests.yml` — create and manage quests, their rotation, scaling and rewards without touching YAML.

- **Quest list** — every configured quest with its category (Daily / Weekly / Permanent), type and target. Badges flag quests that are **scaled** (per-player target formula) or permission-**gated**.
- **Quest editor** — create or edit a quest: type (mine blocks, sell, earn currency, playtime, reach balance, prestige, rebirth, trigger enchants, …), target, category & weight, rewards, an optional **scaling** formula, and an optional **permission** gate.
- **Delete** quests with a confirmation step.
- Changes are written to `quests.yml` and the module is reloaded live.

Requires `QUESTS_VIEW` to open and `QUESTS_MANAGE` to edit. Per-player quest management (reroll / reset) is on **Player Detail → Quests**; a server-wide **Reset All Quests** lives in Danger Zone.

---

### Battle Pass

*(Requires the `battlepass` module to be enabled)*

Manage the Battle Pass **season, XP curve and tier rewards** — a visual editor for `battlepass.yml`.

- **Season tab** — the season id/name and XP-curve settings.
- **Tiers tab** — every tier with its Free and Premium rewards; open a tier to edit its rewards.
- **Start a new season** — archives current progress and begins a fresh season.
- Changes are written to `battlepass.yml` and reloaded live.

Requires `BATTLEPASS_VIEW` to open and `BATTLEPASS_MANAGE` to edit (with granular `BATTLEPASS_TIER`, `BATTLEPASS_SETTINGS` and `BATTLEPASS_NEW` gating the tier, season-settings and new-season actions). Per-player XP/tier is on **Player Detail → Battle Pass**.

---

### Daily Rewards

*(Requires the `dailyrewards` module to be enabled)*

Manage the login **reward cycle and streak milestones** without editing config by hand.

- **Cycle tab** — the day-by-day reward cycle; add, edit or delete each day's rewards.
- **Milestones tab** — streak-milestone bonuses (e.g. 7 / 14 / 30-day); add, edit or delete each milestone.
- Changes are written to disk and reloaded live.

Requires `DAILYREWARDS_VIEW` to open and `DAILYREWARDS_MANAGE` to edit. Per-player streak data is on **Player Detail → Daily Rewards**.

---

### Pickaxe Quality

*Requires the `pickaxe_quality` module.*

**Tier Ladder** lists every quality tier with its display name, cost and cost currency, required pickaxe level, permission, and each currency multiplier. This is the ladder X-Prison itself resolved from `pickaxe-quality.yml` — formula and per-tier overrides already applied — so it matches exactly what your players are buying.

Costs are shown formatted, with the exact value available on hover. Quality costs reach OP-prison scale, and the panel carries them at full precision rather than rounding.

**Formula** edits the `tier-formula` block: max tier, cost currency and cost expression, display name, per-currency multiplier expressions, and the pickaxe-EXP and Battle-Pass-XP multipliers. Saving reloads the module immediately — no restart.

**Settings** toggles `apply-to` for currencies, pickaxe EXP and Battle Pass XP, and sets the base (tier 0) display name.

Clicking a tier opens its **override**, letting you pin a specific display name, cost, cost currency, required level, permission or reward commands for that one tier, leaving the rest on the formula. Removing the override returns the tier to the generated values.

> The `quality_menu` block is deliberately not editable here. GUI layout — slots, decorations, lore — is a different kind of editing, and round-tripping it through a web form risks losing decoration entries. Edit that block in the file directly.

---

### Pickaxe Skins

*Requires the `pickaxe_skins` module.*

A card per skin showing its rendered name, description, custom model data, currency multipliers and permission. Create, edit and delete skins, all written to `pickaxe-skins.yml` and hot-reloaded.

A player's active skin is shown on the **Pickaxe** tab of their profile, where you can apply a different one or clear it.

> The panel can show a skin's **custom model data number**, but not the model itself — the appearance comes from your server's resource pack, which the browser has no access to.

---

### Pickaxe Levels

*Requires the `pickaxe_levels` module.*

**Curve** edits the `levels-formula` block (formula, max level, display name) and shows the resolved ladder — every level with the EXP required to reach it. Clicking a level opens its override for a custom display name, explicit `exp_required` or reward commands.

**Sources** toggles which activities grant pickaxe EXP (manual mining, area enchants, Auto Miner, other plugins via the API) and configures the progress bar.

**XP per block** edits `exp-per-block`, using the same material picker as the rest of the panel — vanilla blocks plus ItemsAdder, Nexo and Oraxen custom blocks.

> If you enter an `exp_required` **higher** than the generated curve for that level, the panel refuses it and tells you the expected value. A ladder whose EXP requirement does not increase causes X-Prison to discard `levels-formula` entirely and fall back to the explicit `levels` list — a silent change in behaviour that is very hard to trace back afterwards.

---

### Live Mining

*Requires the `mining_stats` module.*

**Live** shows every online player, how many blocks they have broken, what they have earned per currency, and which enchants have fired.

> **These are not lifetime totals.** They cover a rolling window — the same one [Mining Stats](https://github.com/Drawethree/X-Prison/wiki/Mining-Stats) uses for the mining summary, 60 seconds by default — and reset at the end of every window. Only players who are **currently online** appear; a player who has not mined this window shows "Not mining" rather than `0`. The page states the window length it is using.

**Settings** edits the mining summary (enabled, window length, message lines and formats) and the Mining HUD (enabled, refresh rate, rate windows, PlaceholderAPI parsing, format). If the HUD is enabled while AutoSell's earnings action bar is also on, the page warns you — both write to the same line.

---

### Logs

Reads X-Prison's own log directory, so you do not need SSH or a file manager to answer "what happened".

- Pick any file: `latest.log`, `errors/errors.log`, `debug/debug.log`, or any rotated archive. Compressed `.gz` rolls are read transparently.
- Files are grouped by the folder they live in. Since X-Prison `2026.3.6.2` the log directory is `latest.log` plus `archive/`, `errors/`, `debug/` and `dumps/`, and the picker labels each file accordingly.
- Filter by level, search the text, and choose how many lines to tail (up to 2000).
- Optional 5-second auto-refresh.
- Download any file for attaching to a bug report.

If file logging is switched off in [`logging.yml`](https://github.com/Drawethree/X-Prison/wiki/logging.yml), the page says so and links to Settings.

> **`LOGS_VIEW` is not granted to demo accounts.** Log files contain real player names, UUIDs, file paths and sometimes IP addresses.

---

### Settings

Edit the most important `config.yml` options live without opening files or restarting the server. Changes are saved to disk and reloaded immediately.

**General**
| Setting | Description |
|---|---|
| Debug Mode | Toggle verbose console logging |
| Enable Metrics (bStats) | Toggle anonymous usage statistics |
| Use MiniMessage | Toggle MiniMessage tag parsing across all plugin texts |
| Plugin Prefix | The `[X-PRISON]` prefix string (MiniMessage format; also available as `%xprison_prefix%` via PlaceholderAPI) |
| Player Data Save Interval | How often (minutes) all online player data is auto-saved as a safety checkpoint; set to `0` to disable |

**Time & dates** (1.7.0+, X-Prison 2026.3.10.2+) — the core's `time:` section: the time zone every reset, season date, menu date and log file runs on; the date format for menus; the short countdown labels (`d/h/m/s` + separator) and the full unit names (`Seconds`, `Minutes`, …). The zone is validated in the browser and shows the current time in that zone; labels preview as you type. Daily Rewards and Quests no longer carry a zone of their own - their reset hours use this one.

**Supported Pickaxes** — the list of material names (e.g. `DIAMOND_PICKAXE`) that X-Prison enchants can be applied to. Add or remove entries with the dynamic list editor.

**Main Command Aliases** — additional aliases for the `/xprison` command (e.g. `prison`, `xp`). Takes effect after a server restart.

---


The page is split into five tabs:

- **General** — the `config.yml` settings described above.
- **Player Experience** — the parts of `config.yml` that shape what a player sees:
  - **Progress bars** — the filled and empty colours used by every bar the plugin draws (ranks, prestige, pickaxe levels, the battle pass and the `%…_progress_bar%` placeholders). Raw MiniMessage, so hex and gradients work, with a live preview of the bar as you type.
  - **Welcome back summary** — whether it is sent, how many seconds after joining, the header, and the three lines for an unclaimed daily reward, finished quests and remaining Auto Miner time.
  - **Toggles menu** — the `/toggles` menu layout: title, rows, slots, command aliases, the on/off state text, and the item shown for each switch.
  - **Feedback sounds** — the success, error, info and menu page-turn sounds.
- **Menus & NPCs** — the *open a menu for another player* switch that makes NPC-driven menus work, and its four messages. This is what lets a Citizens NPC run `daily %player%` from console and have the menu open for whoever clicked it.
- **Logging** — everything in [`logging.yml`](https://github.com/Drawethree/X-Prison/wiki/logging.yml): whether file logging is on, the directory and level, flush behaviour, rotation size and daily rolling, compression, retention by age and total size, and the separate `errors.log` and `debug.log` files.
- **History** — [History](https://github.com/Drawethree/X-Prison/wiki/History) retention (max age, cleanup interval, clean on startup), the in-game view limit, and per-event toggles controlling which events are recorded at all.

Saving Logging re-reads the config and reconfigures the log handler live. Saving History reloads the History module. Neither needs a restart.

### Config Health

*Requires X-Prison `2026.3.7.0` or newer.*

Runs X-Prison's own configuration linter and shows what it finds — the same checks as
`/xprison lint`, without anyone needing to be in-game to run it.

**Findings**

| Severity | Meaning |
|---|---|
| **Error** | The affected feature will not work as written |
| **Warning** | Usable, but probably not what you meant |

Findings are grouped by the file or section they belong to, and groups containing an error are listed
first, so the things that are actually broken lead. The linter checks:

- enchants fighting over the same GUI slot, across all four enchant menus
- enchants priced in a currency that does not exist
- an empty `supported-pickaxes` list
- mines whose block percentages do not total 100 %, or that have no teleport point

**Startup warnings**

The warnings X-Prison collected while enabling — the same digest printed at the end of startup, kept
so it can be read long after the console has scrolled past it. This list is fixed once startup
completes and does not change until the next restart.

**Modules**

The enabled state of every module, so a "feature isn't working" report can be answered without
leaving the page.

> `DIAGNOSTICS_VIEW` is **not** granted to demo accounts. Lint findings and startup warnings can
> contain file paths and configuration details.

---

### Progression

Edit the rank, prestige and rebirth ladders directly — costs, prefixes, and the commands each rung
runs. One tab per ladder.

**Ladder entries**

| Field | Notes |
|---|---|
| Id | A whole number; the ladder is ordered by it |
| Prefix | MiniMessage, with a live preview of how it will render |
| Cost | Ranks and prestiges only. Carried as text, so OP-scale numbers are not rounded |
| Commands | Run from console when the player reaches this rung |

**Rebirth requirements** are edited as a proper list: each one is a `rank`, `prestige` or `currency`
requirement with its own value, and each can be switched **off without deleting it** — which is how
`rebirths.yml` expresses a requirement you want to keep but not enforce yet.

**Automation** *(per tab)*

The per-player automation added in X-Prison `2026.3.6.2`:

| Setting | What it does |
|---|---|
| Auto Rankup / Prestige / Rebirth | The **server switch** — whether the feature exists at all |
| Check interval | How often, in seconds, online players are checked |
| Toggle name | What the switch is called in the player's `/toggles` menu |
| On by default | What a player who has never opened `/toggles` follows |

The prestige tab also holds the **first-prestige confirmation** screen and the max-prestige hint that
points players at `/rebirth`; the rebirth tab holds the **rebirth confirmation** screen. Both take
MiniMessage lore with `%current%` / `%next%` (and `%cost%` for prestige).

> Deleting a rung leaves its section heading in the file on purpose — X-Prison's config updater only
> honours a deletion while the section it belongs to is still declared. Without that, the entry would
> reappear on the next restart.

---

### Milestones

Full editor for [`milestones.yml`](https://github.com/Drawethree/X-Prison/wiki/milestones.yml) — the
titles, sounds, fireworks, broadcasts and commands that fire when a player crosses a threshold.

**Per milestone**

| Field | Notes |
|---|---|
| Id | Becomes the config key; letters, digits, `_` and `-` |
| Type | `rank`, `prestige`, `rebirth`, `pickaxe-level`, `blocks` or `playtime` |
| Triggers at | The value that fires it |
| Exact only | Fire only when the player lands exactly on that value |
| Title / Subtitle | On-screen title, MiniMessage, with a live preview |
| Message | Sent to the player in chat |
| Broadcast | Sent to everyone. Placeholders: `%player%`, `%value%` |
| Sound / Firework | Optional feedback |
| Commands | Run from console |

A master switch silences every milestone without deleting any of them.

> **`blocks` and `playtime` ignore "Exact only".** They are counters that climb in jumps rather than
> one step at a time, so X-Prison fires them once when the threshold is crossed. The editor hides the
> switch for those two types rather than letting you set something the server will quietly ignore.

---

### Bombs

*Requires the `bombs` module.*

Edit the bomb types themselves, not just hand them out.

**Bomb Types tab** — per bomb: radius, fuse length, drop and explode sounds, and the item it appears
as (material, MiniMessage name with a live preview, lore, and custom model data). Lore keeps blank
lines, because those are deliberate spacing.

**Settings & Messages tab** — the throw cooldown, which events set a bomb off, the `/bombs` command
aliases, and every message the module sends, including `not_in_mine`. Every message previews as it
will read in chat.

**Give tab** — hand a bomb to an online player: search the player, pick a bomb type, choose an
amount of 1–64. The list here is what the module has actually loaded, which is not necessarily what
the Bomb Types tab shows if a definition has been edited but not reloaded. The action is
audit-logged.

Giving and editing are separate permissions: the Give tab needs `GIVE_BOMB`, the other two need
`BOMBS_VIEW`, and editing needs `BOMBS_MANAGE`. An account with only `GIVE_BOMB` opens the page
straight onto Give and sees nothing else.

> ⚠ **Bombs only work inside a mine region.** Since X-Prison `2026.3.6.1` a bomb only detonates inside
> a WorldGuard region flagged `mine-bombs: ALLOW`. Mines created after that release get the flag
> automatically; on every region that already existed you must run
> `/rg flag <region> mine-bombs allow` once, or the throw is refused and the player keeps the bomb.
> The page carries this reminder too.

---

### Modules

Toggle any of X-Prison's 16+ modules on or off without editing `config.yml`. Changes are saved to disk immediately.

> Disabling a module prevents it from processing events and commands. The module is fully unloaded on the next server restart.

**Module descriptions**

| Config key | Description |
|---|---|
| `currencies` | Manage token, gem, and custom currency economies |
| `blocks` | Track total blocks mined per player |
| `ranks` | Rank-up progression using in-game currency |
| `prestiges` | Prestige system — reset ranks for a title and reward |
| `rebirths` | Rebirth system — reset prestiges for a title and reward |
| `multipliers` | Global and per-player currency earn multipliers |
| `enchants` | Custom pickaxe enchantments (Fortune, Explosive, etc.) |
| `autosell` | Automatically sell mined blocks for currency |
| `autominer` | Let offline players continue mining automatically |
| `pickaxe_levels` | Pickaxe XP and level-up progression system |
| `pickaxe_skins` | Cosmetic pickaxe skins and particle effects |
| `gangs` | Player gang system with leaderboard and value tracking |
| `mines` | Mine creation, block palettes, and scheduled resets |
| `bombs` | Give TNT bombs that clear large mine areas |
| `history` | Log of admin and player progression actions |
| `mining_stats` | Per-player mining statistics and leaderboards |
| `quests` | Daily / weekly / permanent quests with rewards |
| `battlepass` | Seasonal Battle Pass with free & premium tiers |
| `dailyrewards` | Daily login rewards with streaks & milestones |

---

### Addons

Manage X-Prison addons at runtime.

- View all loaded addons: name, version, author, description, minimum X-Prison version, and enabled state
- **Enable / Disable** any addon with a single click
  - The Dashboard addon itself cannot be disabled from this page (button is locked with a tooltip)
- **Upload** a new addon JAR (`.jar` files only, max 50 MB)
- **Load Now** button appears after a successful upload — loads the JAR at runtime without a server restart (experimental)

---

### Staff Manager *(Admin only)*

Create and manage additional dashboard accounts without sharing your superuser credentials. Only ADMIN accounts can open this page.

**Account roles**

| Role | Access level |
|---|---|
| **ADMIN** | Full access to everything. The superuser account bootstrapped from `config.yml` always has this role and cannot be edited through the UI. |
| **STAFF** | Access to the sections you explicitly grant via granular permission checkboxes. |
| **DEMO** | Read-only. All write operations are blocked at the API level regardless of the page. A visible amber "Demo mode" banner is shown in the sidebar. Intended for showing the dashboard to potential customers without any risk of accidental changes. |

**STAFF permissions**

| Category | Permission | What it grants |
|---|---|---|
| Players | View players | Search players, open Player Detail, view history |
| Players | Manage players | Set rank / prestige / rebirth, adjust currency, kick, message, view/set multipliers |
| Mines | View mines | List mines and their current state |
| Mines | Reset mines | One-click mine reset |
| Mines | Manage mines | Edit block palette, effects and reset type; rename, set reset interval, delete |
| Leaderboards | View leaderboards | Read leaderboard tables |
| Auto Miner | View Auto Miner | View the Auto Miner page (regions & tiers) and a player's Auto Miner data |
| Auto Miner | Manage Auto Miner | Set a player's Auto Miner time & tier, and reset their lifetime stats |
| Gameplay | Give Pickaxe | Build and give custom enchanted pickaxes (Pickaxe Creator) |
| Pickaxe | Pickaxe Quality (view / manage) | View the tier ladder; edit the formula, tier overrides and a player's tier |
| Pickaxe | Pickaxe Skins (view / manage) | View the skin catalogue; create/edit/delete skins and set a player's skin |
| Pickaxe | Pickaxe Levels (view / manage) | View the level curve; edit the formula, XP sources, XP per block and level rewards |
| Mining Stats | Mining Stats (view / manage) | View live mining activity; edit the mining summary and HUD settings |
| Engagement | Quests (view / manage) | View the Quests editor; create/edit/delete quests and manage a player's quests |
| Engagement | Battle Pass (view / manage) | View the Battle Pass editor; edit season, tiers & rewards, start a new season, set a player's XP |
| Engagement | Daily Rewards (view / manage) | View the Daily Rewards editor; edit the cycle & milestones, and manage a player's streak |
| Gangs | View gangs | List gangs and view member rosters |
| Gangs | Manage gangs | Set gang value, kick members, transfer ownership, disband |
| Economy | Multipliers | View and set global multipliers |
| Economy | Sell prices | View and edit global / region sell prices |
| Economy | Currencies | View, create, edit, and delete currencies |
| Economy | Block Rewards (view) | View block milestone rewards |
| Economy | Block Rewards (manage) | Create, edit, and delete block milestone rewards |
| Progression | Progression (view / manage) | View the rank, prestige and rebirth ladders; edit their entries, automation settings and confirmation screens |
| Engagement | Milestones (view / manage) | View configured milestones; create, edit and delete them |
| Gameplay | Bombs (view / manage) | View bomb definitions; edit bomb types, settings and messages |
| Server Config | Settings | View and edit `config.yml`, `logging.yml` and `history.yml` values |
| Server Config | Modules | View and toggle module enabled state |
| Server Config | Addons | View, toggle, upload, and load addons |
| Admin Tools | Audit Log | View the full dashboard action log |
| Admin Tools | Logs | Read and download X-Prison's log files |
| Admin Tools | Config Health | Run the configuration linter and read startup warnings and the permission catalog |
| Admin Tools | Danger Zone | Send broadcasts and run season reset |
| Admin Tools | Give Bomb | Hand bombs to online players, from the Give tab on the Bombs page |

> DEMO accounts always have read access to Players, Mines, Leaderboards, Auto Miner, Gangs, Global Multipliers, Sell Prices, Currencies, Settings, Modules, Addons, Block Rewards, Pickaxe Quality, Pickaxe Skins, Pickaxe Levels, Mining Stats, Progression, Milestones and Bombs regardless of which permissions are configured. Permissions are irrelevant for DEMO — the role itself is always read-only.
>
> **Logs and Config Health are the two exceptions: DEMO accounts cannot read either.** Log files, lint findings and startup warnings contain real player names, UUIDs and file paths, which a demo account shown to a stranger must not expose.

> ⚠ **New permissions are never granted to existing accounts.** After updating the addon, a staff
> account that had everything before will not see the new pages until you tick the new permissions
> here. ADMIN accounts are unaffected.

**Managing accounts**
- You cannot edit or delete your own account from this page.
- ADMIN accounts are never shown in the staff list (you cannot accidentally delete the superuser through the UI).
- Role and permission changes take effect immediately on the next API request — the affected user does not need to log out and back in.
- Passwords are bcrypt-hashed (cost 12). On edit, leave the password field blank to keep the existing password unchanged.

**Active Sessions**

The Staff Manager also lists **everyone currently signed in** across all accounts. Each session can be **revoked** with one click, forcing that browser to re-authenticate — useful if a device is lost or a staff member should be signed out immediately. Admins can revoke any session; each user can revoke their own other sessions. Your own current session is labelled and cannot revoke itself. Revocations are audit-logged (`SESSION_REVOKE`, `SESSION_REVOKE_OTHERS`, `SESSION_REVOKE_ADMIN`).

> Sessions became individually revocable when login tokens were made stateful. As part of that upgrade, **all staff must log in once** after updating (pre-upgrade tokens are rejected).

**In-game permission reference**

At the bottom of the page, every permission node **X-Prison itself** checks, grouped by area, each
with a plain-English description of what it gates. It is generated from the plugin's own constants,
so it is always complete and correct for the version you are running — the same data as
`/xprison perms`. Nodes marked with a trailing `.*` are prefixes completed at runtime (per mine, per
currency, and so on) and are never checked verbatim.

> These are **Minecraft permissions for your permissions plugin**, not dashboard account permissions.
> The two lists are unrelated. Requires X-Prison `2026.3.7.0` and the `DIAGNOSTICS_VIEW` permission.

---

### Audit Log

A full-page, timestamped record of every action performed through the dashboard — who changed what, and when. Accessible from the sidebar above Danger Zone.

**Filters**
- Text search (searches username, action type, and detail text)
- Category filter: All, Auth, Players, Economy, Gangs, Server Config, Admin, Staff
- Limit: 100, 250, 500, or 1000 entries
- Manual Refresh button

**Logged action categories**

| Category | Actions |
|---|---|
| Auth | Login (incl. 2FA logins and 2FA failures), login failure, demo login, enable / disable 2FA, regenerate recovery codes, revoke session |
| Players | Set rank, set prestige, set rebirth, set currency, kick, message player |
| Economy | Set/reset global multiplier, set player multiplier, add/remove global sell price, add/remove region sell price, create/update/delete currency, set/delete block reward |
| Gangs | Disband gang |
| Server Config | Update settings, toggle module, toggle addon, upload addon, load addon at runtime |
| Admin | Broadcast, season reset, give bomb |
| Staff | Create/update/delete staff account |

Each entry shows: timestamp (MM-DD HH:MM:SS), username, colour-coded action badge, and a details string describing exactly what changed.

---

### Security (Two-Factor Authentication)

A per-account security page for managing **two-factor authentication (2FA)**. It is opened from the **user menu** in the top bar (your account name → **Security**), not from the sidebar. Every account except DEMO accounts can manage its own 2FA here — each user enrols their own device; there is no server-wide toggle.

2FA uses **time-based one-time passwords (TOTP)** and works with any standard authenticator app — Google Authenticator, Authy, 1Password, Microsoft Authenticator, etc. No SMS, email, or external service is involved.

**Status card**
- Shows whether 2FA is currently **Enabled** or **Disabled** for your account
- When enabled, shows how many single-use **recovery codes** remain

**Enabling 2FA**
1. Click **Enable Two-Factor Authentication** and confirm your account password.
2. A setup wizard shows a **QR code** (and a manual Base32 key for apps that can't scan). Scan it with your authenticator app.
3. Enter the current **6-digit code** from the app to verify and activate 2FA.
4. A set of **10 recovery codes** is shown **once** — copy or download them and store them somewhere safe. They are not shown again.

**While enabled**
- **Regenerate recovery codes** — confirm your password to generate a fresh set of 10 codes. The previous codes immediately stop working.
- **Disable 2FA** — confirm your password to turn 2FA off. This also clears all remaining recovery codes.

**Recovery codes**
- 10 single-use codes are generated when you enable 2FA (and whenever you regenerate them).
- Each code works exactly once, as a substitute for the 6-digit app code at login — use them if you lose access to your authenticator device.
- Codes are stored only as bcrypt hashes; the plain-text codes cannot be recovered after the one-time display, so keep your copy.

> Enabling, disabling, and regenerating recovery codes are all audit-logged (`2FA_ENABLE`, `2FA_DISABLE`, `2FA_RECOVERY_REGEN`).

---

### Danger Zone

Advanced server management actions.

**Broadcast** *(requires `BROADCAST` permission)*
- Message textarea (max 500 characters with live counter)
- **Raw MiniMessage**, exactly as everywhere else in X-Prison's configuration — gradients, hex colours and formatting all work. Legacy `&` codes are still accepted.
- Live preview that renders what you typed, so a gradient looks like a gradient before you send it
- **Send to all players** button — delivers the message to every online player and the console; action is audit-logged

**Reset All Quests** *(requires `QUESTS_MANAGE` permission)*

Permanently wipes **every** player's quest progress and claims; online players are immediately re-assigned a fresh rotation. Guarded by a confirmation dialog. *(Only shown when the Quests module is enabled.)*

**Season Reset** *(requires `SEASON_RESET` permission)*

Wipe selected player data in bulk. Each operation can be individually toggled:

| Operation | What it wipes | On by default |
|---|---|---|
| Reset Ranks | Resets all players to rank A | Yes |
| Reset Prestiges | Resets all players to prestige 0 | Yes |
| Reset Rebirths | Resets all players to rebirth 0 | Yes |
| Reset Blocks | Resets all block counts to 0 | Yes |
| Reset Currencies | Resets all currency balances to 0 | Yes |
| Reset Auto-Miner Time | Resets all auto-miner time to 0 | Yes |
| Reset Player Multipliers | Clears all personal multipliers | No |

Type `SEASON RESET` exactly in the confirmation field to unlock the button. A live progress bar and step counter update via SSE as the reset runs. Any errors are shown in a red list; a success message is shown when the reset completes without errors.

> ⚠ Season reset is **permanent and irreversible**. Take a full database backup before proceeding.

---

## Authentication & Security

- The dashboard uses **JWT** (JSON Web Token) authentication. Tokens expire after the number of hours set in `jwt.expiry-hours` (default 24).
- All API routes require a valid token. The login page and the demo-availability check are the only public endpoints.
- Passwords are stored as **bcrypt hashes** (cost 12). The plain-text password in `config.yml` is only read once on first start to create the initial hash.
- The JWT secret is auto-generated on first start and written to `config.yml`. Keep it private — anyone who knows the secret can forge tokens.
- For production use, set `cors.allowed-origins` to your panel's domain to prevent cross-origin requests from other sites.

**Accounts and roles**

The superuser bootstrapped from `config.yml` always has the **ADMIN** role. Additional accounts can be created from the [Staff Manager](#staff-manager-admin-only) page:

- **ADMIN** — unrestricted access. Only the superuser has this role; it cannot be assigned through the UI.
- **STAFF** — access limited to the permissions explicitly granted by an admin.
- **DEMO** — read-only. All write operations are rejected at the API layer (HTTP 403) regardless of which page is open. Use this role to give potential customers a live preview of the dashboard.

**Demo Login**

When `demo.enabled: true` is set in `config.yml`, the login screen fills in the demo account's username and password, and a **Try Demo** button signs in with one click — a "No login required · Read-only access" subtitle sits under it. The credentials are only sent to the browser while demo mode is on. Any write action from a demo session shows a toast: "You are in demo mode — data cannot be modified." Demo is **off** by default; turning it on publishes those credentials, so do not reuse a password that means anything elsewhere.

**Two-Factor Authentication (2FA)**

Any non-demo account can protect its login with a **time-based one-time password (TOTP)**, managed from the **Security** page (top-bar user menu). 2FA is opt-in per account — each user enrols their own authenticator device.

- 2FA is a self-contained TOTP implementation (RFC 6238): 30-second step, 6 digits, HMAC-SHA1, compatible with Google Authenticator, Authy, 1Password, Microsoft Authenticator, etc. No external service, SMS, or email is used.
- **Login flow with 2FA:** after a correct username and password, the server returns a short-lived pre-authentication challenge instead of a session. The user enters the current 6-digit code (or a recovery code) to complete the login and receive their JWT session.
- Codes are accepted within a ±1 time-step window to tolerate minor clock skew, and verified in constant time.
- **Recovery codes:** 10 single-use codes are issued at enrolment as a backup for a lost authenticator. Each can be used once in place of the app code at login. They are stored only as bcrypt hashes and shown in plain text just once.
- The TOTP secret is generated server-side and only ever leaves the server as the initial QR / setup key.

**Brute-force protection**

- **Login:** per-IP rate limiting on the password step — 5 failed attempts within 60 seconds triggers a temporary lockout. Subsequent attempts return HTTP 429 with a `Retry-After` header.
- **2FA step:** the verification step is throttled per account — 5 failed codes within 5 minutes blocks further attempts (HTTP 429) so the pre-auth window can't be used to brute-force a 6-digit code or a recovery code.

---

## Real-Time Events (SSE)

The dashboard maintains a persistent connection to the server using **Server-Sent Events** (`/api/events/stream`). The following events trigger automatic UI updates without a manual page refresh:

| Event | Pages updated |
|---|---|
| Player join | Dashboard (online player list + count), Players list (status badge) |
| Player quit | Dashboard (online player list + count), Players list (status badge) |
| Mine reset | Mines page (card refreshes automatically) |
| Season reset progress | Danger Zone (progress bar and step counter) |
| Rank up / Prestige / Rebirth | Home activity feed, open player profile |
| Pickaxe level up | Home activity feed, Pickaxe leaderboard |
| Pickaxe quality upgrade | Home activity feed, player Pickaxe tab |
| Battle Pass tier up | Home activity feed, Battle Pass page |
| Quest complete | Home activity feed, Quests page |
| Gang created / disbanded | Home activity feed, Gangs page |

Events are filtered by permission — an account only receives events for data it is allowed to see.

Currency gains are deliberately **not** streamed. On a busy mining server they fire many times a second per player, which would crowd out everything else on the connection.

---

## Troubleshooting

**"Connection refused" when opening the panel URL**
- Confirm the server is running and the addon loaded without errors (check console or run `/xprison addons`).
- Verify the configured port is not blocked by your firewall or hosting provider.

**"401 Unauthorized" after logging in**
- Your session token has expired. Refresh the page to be redirected to the login screen.
- If the issue persists, check that `jwt.expiry-hours` is set to a positive value.

**Blank page or "404" for a sub-page**
- This is a Vue Router SPA — the server handles the fallback. It should not occur normally. Clear your browser cache and reload.

**Palette save fails with "Total percentage exceeds 100%"**
- The sum of all block percentages in the palette editor is over 100. Adjust the values until the total indicator turns green.

**Block icon shows a grey cube**
- The block material name is not a standard vanilla block (or a recognised custom block). Check the material name spelling. The icon is loaded from the Minecraft assets CDN; custom blocks (ItemsAdder) will always show the fallback cube.

**A module link is greyed out with "Module Disabled"**
- The corresponding X-Prison module is turned off. Go to the **Modules** page and enable it, then restart the server if required.

---

## Frequently Asked Questions

**Can I access the dashboard from outside my server machine?**
Yes. Open the configured port on your firewall / hosting panel and navigate to `http://<public-ip>:<port>`. For production use, consider placing it behind a reverse proxy (nginx, Caddy) with HTTPS.

**Can I add multiple dashboard accounts?**
Yes. Open the **Staff Manager** page (visible to admin accounts only) and create as many STAFF or DEMO accounts as you need. Each STAFF account gets its own set of granular permissions. DEMO accounts are always read-only and are useful for showing the dashboard to potential customers.

**How do I give a staff member access only to Players and Mines?**
Create a STAFF account and tick only `Players (View)`, `Players (Manage)`, `Mines (View)`, `Mines (Reset)`, and `Mines (Manage)`. They will see a 403 Forbidden response for any section not covered by their permissions.

**Does this work with ItemsAdder?**
Yes. When ItemsAdder is installed and enabled, its custom block IDs (in `namespace:id` format) automatically appear in the Mine Palette editor and Sell Prices block picker.

**Will the dashboard survive a `/xprison reload`?**
Yes. The HTTP server is managed by the addon lifecycle, not the plugin reload cycle. A `/xprison reload` does not restart the dashboard.

**Is the dashboard included in X-Prison or sold separately?**
The Dashboard is a separate premium addon sold independently. It requires X-Prison `2026.2.2.4-BETA` or newer.

**How do I show my customers the dashboard without risking data changes?**
Set `demo.enabled: true` in the addon config — it is **off** by default. The login page then fills in the demo credentials and offers a "Try Demo" button for one-click read-only access.

**How do I enable two-factor authentication?**
Open the **user menu** in the top bar (your account name) → **Security**, then click **Enable Two-Factor Authentication**. Confirm your password, scan the QR code with an authenticator app (Google Authenticator, Authy, 1Password, …), and enter the 6-digit code to activate it. Be sure to save the 10 recovery codes shown afterwards — they are displayed only once. 2FA is available to every account except DEMO accounts, and each user enrols their own device.

**I lost my authenticator device — how do I sign in?**
Use one of the **recovery codes** you saved when enabling 2FA: enter it instead of the 6-digit code at the 2FA prompt. Each recovery code works only once. After signing in, go to **Security** to disable 2FA or re-enrol a new device (and regenerate a fresh set of recovery codes). If you have also lost your recovery codes and are locked out, an admin can clear the account's 2FA by resetting the addon database as described under [Configuration](#configuration).
