# Dashboard Addon

The Dashboard addon is an optional premium add-on for X-Prison that provides a full-featured web admin panel accessible from any browser. The HTTP server runs embedded inside your Minecraft server process — no external hosting, no reverse proxy, no additional software required.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-Prison** | `2026.2.2.4-BETA` or newer |
| **Java 17+** | Required |
| **Paper / Spigot / Folia** | 1.13 – latest |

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
```

| Option | Default | Description |
|---|---|---|
| `port` | `8085` | TCP port the HTTP server binds to |
| `superuser.username` | `admin` | Login username |
| `superuser.password` | `changeme` | Login password (stored as bcrypt hash after first start) |
| `jwt.secret` | _(auto)_ | Leave blank — a random secret is generated on first start |
| `jwt.expiry-hours` | `24` | How long a login session remains valid |
| `cors.allowed-origins` | `*` | Restrict CORS to a specific domain in production |

> **Changing the password:** Edit `superuser.password` in `config.yml`, delete the addon's SQLite database file (`Dashboard.db` in the same folder), then restart the server. The new password will be hashed and stored.

---

## Pages

### Dashboard (Home)

The landing page shows a live overview of your server:

- **Online Players** — current count vs. max capacity
- **TPS** — colour-coded green (≥18), yellow (≥15), red (<15)
- **RAM** — used / max MB with a progress bar
- **Mine Count** and **Active Multipliers** count
- **Active Multipliers list** — currency, multiplier value, and expiry time
- **Online Players list** — Minecraft head avatars, player names (click to open the player detail page), rank and prestige prefixes, live green pulse indicator
- Player list auto-refreshes every 30 seconds and updates instantly on join/quit events via SSE

---

### Players

Search and browse all players who have ever joined your server:

- Paginated search by player name
- Click any result to open the **Player Detail** page

**Player Detail** — full per-player management in four tabs:

| Tab | What you can do |
|---|---|
| **Overview** | View and set rank, prestige, and rebirth; kick the player; send an in-game private message |
| **Currencies** | View all balances with prefix/suffix labels; set, add, or subtract any amount |
| **Multipliers** | View active personal multipliers per currency; set a new multiplier with duration; reset |
| **History** | Paginated log of all changes made to this player through the dashboard |

> Changes to offline players are supported — ranks, prestiges, rebirths, and currency balances are written directly to the database.

---

### Mines

Manage every mine from a collapsible card list:

- **Header row** — mine name, fill-% progress bar, current/total block count, player count, resetting/idle badge, one-click **Reset** button
- **Block Palette** — editable table with Minecraft block icons (fetched from Minecraft Wiki), percentage input per block, live stacked colour bar chart, total % indicator (green = 100 %, yellow = under, red = over), **Save Palette** button
  - Supports ItemsAdder custom block IDs (e.g. `mynamespace:myblock`) if ItemsAdder is installed
- **Mine Effects** — add/remove potion effects with level; choose from all vanilla effect types; **Save Effects** button
- **Reset Type** — toggle between `INSTANT` and `GRADUAL`; applied immediately on click
- Mine data refreshes in real time when a reset completes (via SSE)

---

### Leaderboards

Top-10 leaderboard tables for:

- **Rank** — highest rank reached
- **Prestige** — highest prestige reached
- **Rebirth** — highest rebirth reached
- **Per-currency** — one tab per configured currency (shown with display name, prefix, and suffix)

Each entry shows the player's Minecraft head, name, and value.

---

### Gangs

Browse all gangs on the server:

- Searchable gang list: name, member count, level, total blocks mined
- Expand any gang to view the full member roster and member ranks
- **Disband** a gang with a confirmation step

---

### Global Multipliers

Set server-wide event multipliers for each configured currency:

- One card per currency — shows display name with prefix/suffix chips
- Displays the current multiplier value and time remaining, or "No active multiplier"
- Set a new multiplier: value, duration, and time unit (Minutes / Hours / Days)
- Reset a multiplier to inactive at any time

---

### Give Bomb

Give explosion bombs to online players:

- Type-ahead player selector (online players only)
- Select bomb type from your configured bombs list
- Set quantity
- One-click give with success/error toast notification

---

### Sell Prices

Manage AutoSell block sell prices without editing YAML:

- **Global prices** — default prices that apply server-wide; add, edit, or delete any block → price mapping
- **Per-region prices** — collapsible sections per WorldGuard region; same add/edit/delete inline editing
- Both tables use the **block picker** combobox with Minecraft item icons to help select block IDs accurately
- ItemsAdder custom block IDs are included in the picker if ItemsAdder is installed

---

### Currencies

Manage your X-Prison currencies live without editing `currencies.yml`:

- View all currencies: internal name, display name, prefix, suffix, and a formatted amount preview (e.g. `$1,234.56`)
- **Create** a new currency via a modal form
- **Edit** an existing currency's display name, prefix, suffix, and format pattern
- **Delete** a currency with confirmation

---

### Block Rewards

Configure block-milestone rewards without editing `block-rewards.yml` by hand:

- All configured milestones listed in ascending order by block count
- Each row shows the block threshold, the MiniMessage-formatted chat message, and the number of commands attached
- **Edit** any milestone inline: update the message and manage the commands list (add or remove individual commands); click **Save** to persist
- **Delete** any milestone with a single click
- **Add Reward** form at the bottom of the table creates a new milestone with a block count, a message, and optional commands
- Changes are written to `block-rewards.yml` on disk and the in-memory reward map is reloaded instantly — no server restart required

> This page is hidden (and the sidebar link is greyed out with a "Module Disabled" badge) when the Blocks module is turned off.

---

### Settings

Edit the most important `config.yml` options live without opening files or restarting the server. Changes are saved to disk and reloaded immediately.

**General**

| Setting | Description |
|---|---|
| Debug Mode | Toggle verbose console logging |
| Enable Metrics (bStats) | Toggle anonymous usage statistics |
| Use MiniMessage | Toggle MiniMessage tag parsing across all plugin texts |
| Plugin Prefix | The `[X-PRISON]` prefix string (MiniMessage format, also available as `%xprison_prefix%` in PAPI) |
| Player Data Save Interval | How often (minutes) all online player data is saved as a safety checkpoint; set to `0` to disable |

**Item Migrator**

| Setting | Description |
|---|---|
| Enabled | Toggle automatic migration of legacy pickaxe items |
| Run on Player Join | Migrate items when a player logs in |
| Run on Inventory Open | Migrate items when a player opens their inventory |

**Supported Pickaxes** — the list of material names (e.g. `DIAMOND_PICKAXE`) that X-Prison enchants can be applied to. Add or remove entries with the dynamic list editor.

**Main Command Aliases** — additional aliases for the `/xprison` command (e.g. `prison`, `xp`). Requires a server restart to take effect.

---

### Staff Manager *(Admin only)*

Create and manage additional dashboard accounts without sharing your superuser credentials.

**Account roles**

| Role | Access level |
|---|---|
| **ADMIN** | Full access to everything. The superuser account bootstrapped from `config.yml` always has this role. |
| **STAFF** | Access to the sections you explicitly grant via granular permission checkboxes. |
| **DEMO** | Read-only. All write operations are blocked at the API level. Intended for showing the dashboard to potential customers without any risk of accidental changes. A visible amber banner is displayed in the sidebar for demo sessions. |

**STAFF permissions**

| Category | Permission | What it grants |
|---|---|---|
| Players | View players | Search players, open Player Detail, view history/multipliers |
| Players | Manage players | Set rank / prestige / rebirth, adjust currency, kick, message |
| Mines | View mines | List mines and their current state |
| Mines | Manage mines | Reset mines, edit palette / effects / reset type |
| Leaderboards | View leaderboards | Read leaderboard tables |
| Gangs | View gangs | List gangs and their members |
| Gangs | Manage gangs | Disband gangs |
| Economy | Multipliers | View and set global multipliers |
| Economy | Sell prices | View and edit global / region sell prices |
| Economy | Currencies | View, create, edit, and delete currencies |
| Economy | Block Rewards (view) | View block milestone rewards |
| Economy | Block Rewards (manage) | Create, edit, and delete block milestone rewards |
| Server Config | Settings | Edit `config.yml` values |
| Server Config | Modules | Toggle module enabled state |
| Server Config | Addons | Toggle, upload, and load addons |
| Admin Tools | Danger Zone | Broadcast and season reset |
| Admin Tools | Audit Log | View the full dashboard action log |
| Admin Tools | Give Bomb | Give explosion bombs to players |

> DEMO accounts always have read access to Players, Mines, Leaderboards, Gangs, and Block Rewards regardless of which permissions are configured (permissions are irrelevant for DEMO — the role itself is always read-only).

**Managing accounts**
- Only ADMIN accounts can open the Staff Manager page.
- You cannot edit or delete your own account from this page.
- ADMIN accounts are never shown in the staff list (you cannot accidentally delete the superuser).
- Role changes take effect immediately on the next API request — the affected user does not need to log out and back in.
- Passwords are bcrypt-hashed; on edit, leave the password field blank to keep the existing password unchanged.

---

### Modules

Toggle any of X-Prison's 16+ modules on or off without editing `config.yml`. The change is saved to disk immediately.

> Disabling a module does not unload it until the next server restart; it prevents the module from processing events and commands.

---

### Addons

Manage X-Prison addons at runtime:

- View all loaded addons: name, version, author, description, and enabled state
- Toggle any addon on or off
- **Upload** a new addon JAR (file upload)
- **Load** an uploaded JAR at runtime — no server restart needed

---

### Danger Zone

Advanced server management actions that cannot be undone.

**Broadcast**

Send a message to all online players. Supports legacy Minecraft `&` colour codes with a live colour preview as you type.

**Season Reset**

Wipe selected player data in bulk. Select which operations to perform:

| Operation | What it wipes |
|---|---|
| Ranks | Resets all players to rank A |
| Prestiges | Resets all players to prestige 0 |
| Rebirths | Resets all players to rebirth 0 |
| Blocks | Resets all block counts to 0 |
| Weekly Blocks | Resets the weekly leaderboard |
| Currencies | Resets all currency balances to 0 |
| Auto-Miner | Resets all auto-miner time to 0 |
| Player Multipliers | Clears all personal multipliers |

Type `SEASON RESET` exactly in the confirmation field to unlock the button. Progress is tracked live with a step counter and progress bar via SSE.

> ⚠ Season reset is **permanent and irreversible**. Take a database backup before proceeding.

---

### Audit Log

A full-page, timestamped record of every action performed through the dashboard — who changed what, and when.

- Accessible from the sidebar above Danger Zone
- Full-height scrollable list — all recorded entries, no row cap
- Each entry shows the timestamp, username, action category, and a description of the change

---

## Authentication & Security

- The dashboard uses **JWT** (JSON Web Token) authentication. Tokens expire after the number of hours set in `jwt.expiry-hours` (default 24).
- All API routes require a valid token. The login page is the only public endpoint.
- Passwords are stored as **bcrypt hashes** (cost 12) — the plain-text password in `config.yml` is only read once on first start to create the initial hash.
- The JWT secret is auto-generated on first start and written to `config.yml`. Keep it private — anyone who knows the secret can forge tokens.
- For production use, set `cors.allowed-origins` to your panel's domain to prevent cross-origin requests from other sites.

**Accounts and roles**

The superuser bootstrapped from `config.yml` always has the **ADMIN** role. Additional accounts can be created from the [Staff Manager](#staff-manager-admin-only) page:

- **ADMIN** — unrestricted access. Only the superuser has this role; it cannot be assigned through the UI.
- **STAFF** — access limited to the permissions explicitly granted by an admin.
- **DEMO** — read-only. All write operations are rejected by the API regardless of the page being viewed. Use this role to give potential customers a live preview of the dashboard.

**Brute-force protection**

The login endpoint applies per-IP rate limiting: 5 failed attempts within 60 seconds triggers a temporary lockout. Subsequent attempts return HTTP 429 with a `Retry-After` header.

---

## Real-Time Events (SSE)

The dashboard maintains a live connection to the server using **Server-Sent Events**. The following events trigger automatic UI updates without a manual page refresh:

| Event | Pages updated |
|---|---|
| Player join / quit | Dashboard (online player list) |
| Mine reset | Mines page |
| Season reset progress | Danger Zone (progress bar) |

---

## Troubleshooting

**"Connection refused" when opening the panel URL**
- Confirm the server is running and the addon loaded without errors (`/xprison addons` or check the console).
- Check that the configured port is not blocked by your firewall or hosting provider.

**"401 Unauthorized" after logging in**
- Your session token has expired. Refresh the page to be redirected to the login screen.
- If the issue persists, check that `jwt.expiry-hours` is set to a positive value.

**Blank page or "404" for a sub-page**
- This is a Vue Router SPA — the server handles the fallback. It should not occur normally. Clear your browser cache and reload.

**Palette save fails with "Total percentage exceeds 100%"**
- The sum of all block percentages in the palette editor is over 100. Adjust the values until the total indicator turns green.

---

## Frequently Asked Questions

**Can I access the dashboard from outside my server machine?**
Yes. Open the configured port on your firewall/hosting panel and navigate to `http://<public-ip>:<port>`. For production use, consider placing it behind a reverse proxy (nginx, Caddy) with HTTPS.

**Can I add multiple dashboard accounts?**
Yes. Open the **Staff Manager** page (visible to admin accounts only) and create as many STAFF or DEMO accounts as you need. Each STAFF account gets its own set of granular permissions. DEMO accounts are always read-only and are useful for showing the dashboard to potential customers or investors.

**How do I give a staff member access only to Players and Mines?**
Create a STAFF account and tick only `PLAYERS_VIEW`, `PLAYERS_MANAGE`, `MINES_VIEW`, and `MINES_MANAGE`. They will see a 403 Forbidden response for any section not covered by their permissions.

**Does this work with ItemsAdder?**
Yes. When ItemsAdder is installed and enabled, its custom block IDs (in `namespace:id` format) automatically appear in the Mine Palette and Sell Prices block pickers.

**Will the dashboard survive a `/xprison reload`?**
Yes. The HTTP server is managed by the addon lifecycle, not the plugin reload cycle. A `/xprison reload` does not restart the dashboard.

**Is the dashboard included in X-Prison or sold separately?**
The Dashboard is a separate premium addon sold independently. It requires X-Prison `2026.2.2.4-BETA` or newer.
