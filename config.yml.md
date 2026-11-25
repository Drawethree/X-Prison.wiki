```yaml
# Should plugin show debug messages?
debug-mode: false
# Should plugin log all SQL queries?
debug-sql-queries: false
# Should plugin use MiniMessage for all messages/texts/prefixes ?
#
# You normally do not need to touch this. All configs are written in MiniMessage and are rendered
# correctly on every server:
#   - Paper / Folia : rendered with the server's Adventure library - gradients, hover and click all work.
#   - Spigot / Bukkit : automatically rendered down to classic colour codes. Colours, gradients, hex
#     and formatting still display; only hover and click text cannot be shown.
#
# Set this to false to force the classic colour-code renderer even on Paper - useful only if a proxy
# or client-side mod mangles the modern chat format.
use-minimessage: true
# Language of everything players read: chat messages, menus, item names and lore, enchant names.
#   en = English, de = Deutsch, es = Español, fr = Français, pt_br = Português (Brasil)
# This is the server default. Every player can pick their own language with /xprison language
# (see language-menu below); players who never picked one, or picked "Server default", read this one.
# Add your own languages or change any translation in plugins/X-Prison/lang/ (see the README there).
# Only texts you never edited are translated - anything you wrote yourself stays exactly as you
# wrote it. Your files stay in English on disk; the translation is applied when they are loaded.
# Admin tools (the /xprison menus, setup wizard and admin commands) stay in English, and so do
# holograms and the console, which always use this server language.
# Change it, then run /xprison reload or restart.
language: en
# Languages players can pick. Empty = every installed language (the bundled ones plus any you add
# in plugins/X-Prison/lang/languages.yml). The server language above is always available.
# Example: enabled-languages: [en, de]
enabled-languages: []
# Player feedback sounds played on command outcomes (rankup, prestige, purchases,
# admin actions, errors, etc.). Set command-sounds to false to disable all of them.
feedback:
  command-sounds: true
  sounds:
    # Played on successful actions (rankup, prestige, purchase, admin success, ...)
    success: ENTITY_PLAYER_LEVELUP
    # Played on failures (not enough currency, invalid input, no permission, ...)
    error: BLOCK_NOTE_BLOCK_BASS
    # Played on neutral/informational actions (toggles, listings, ...)
    info: BLOCK_NOTE_BLOCK_PLING
    # Played when turning a menu page with the previous/next arrows.
    click: UI_BUTTON_CLICK
# How large numbers are abbreviated in short-format displays and parsed from command input
# (e.g. /<currency> give <player> 10Q). One suffix per 10^3 tier, smallest first.
# Case-sensitive. One suffix per tier:
#   k = 10^3, M = 10^6, B = 10^9, T = 10^12, Q = 10^15, QT = 10^18,
#   S = 10^21, ST = 10^24, O = 10^27, N = 10^30, D = 10^33
number-format:
  suffixes:
    - k
    - M
    - B
    - T
    - Q
    - QT
    - S
    - ST
    - O
    - N
    - D
# Time and date settings shared by the whole plugin. One clock everywhere: daily reward and quest
# resets, Battle Pass season start/end, dates shown in menus (/history, gang invites), the
# plugin's own log files, and every countdown or time unit a player sees.
time:
  # IANA time-zone id, e.g. UTC, Europe/Berlin, America/New_York. Empty = the server's system zone.
  timezone: ""
  # How dates are shown in menus. Java DateTimeFormatter syntax (yyyy = year, MM = month,
  # dd = day, HH = 24-hour, hh = 12-hour, mm = minute, ss = second, a = AM/PM).
  date-format: "yyyy/MM/dd HH:mm:ss"
  # Short labels for countdowns such as mine resets, cooldowns and remaining AutoMiner time.
  # Zero units are skipped, so 1 day 5 minutes renders as "1d 5m".
  duration-units:
    day: "d"
    hour: "h"
    minute: "m"
    second: "s"
    separator: " "
  # Full unit names used where an amount is quoted with its unit, e.g. "x2 Multiplier for 5 Minutes"
  # or the %timeunit% placeholder in autominer.yml.
  unit-names:
    seconds: "Seconds"
    minutes: "Minutes"
    hours: "Hours"
    days: "Days"
# Should plugin send your server data to bStats ? (https://bstats.org/)
enable-metrics: false
# Database type (H2, SQLite, MySQL)
database_type: H2
# MySQL connection details
mysql:
  host: localhost
  port: 3306
  database: dbName
  username: dbUser
  password: dbPass
  # Connect using SSL/TLS. Leave false for a local/trusted database.
  use-ssl: false
  # Server timezone used by the JDBC driver. Use a valid tz id (e.g. UTC, Europe/Berlin).
  timezone: "UTC"
# Connection properties
# HikariCP database connection properties, please refer to https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby for more information
connection_properties:
  connection_timeout: 60000
  idle_timeout: 600000
  keep_alive_time: 0
  max_life_time: 1800000
  # Connections kept warm when idle. Note: SQLite always uses a single connection regardless of these values.
  minimum_idle: 2
  maximum_pool_size: 10
  # Log a warning if a connection is held longer than this many ms (0 disables). Helps catch leaks.
  leak_detection_threshold: 30000
  connection_test_query: "SELECT 1"
  character_encoding: "utf8"
# Enabling / Disabling of specific modules
modules:
  currencies: true
  blocks: true
  ranks: true
  prestiges: true
  rebirths: true
  multipliers: true
  enchants: true
  autosell: true
  autominer: true
  pickaxe_levels: true
  pickaxe_skins: true
  pickaxe_quality: true
  gangs: true
  mines: true
  bombs: true
  history: true
  mining_stats: true
  battlepass: true
  quests: true
  dailyrewards: true
  milestones: true
  boosters: true
  leaderboards: true
  lost_items: true
# Season reset (/xprison menu > SEASON RESET, or /xprison season). Pick what to wipe for a
# new season; History and Boosters are kept unless you tick them. Items in inventories
# (pickaxes, addon items) are never touched - pair the reset with an inventory wipe.
season:
  # Shown in the reset menu and as %xprison_season_id% / %xprison_season_name%.
  id: '1'
  name: 'Season 1'
  start-date: ''
  # Start the next Battle Pass season (season.id + 1 in battlepass.yml) when Battle Pass is reset.
  roll-battlepass: true
  # How many OTHER players may be online during a reset (the admin running it does not count).
  # 0 = everyone else must be offline. -1 = no limit (not recommended - online players keep
  # playing on data that is being wiped).
  max-online-players: 0
  # Currencies the reset never touches - balances players paid real money for. 'credits' is the
  # store currency; add any other premium currency here, or set [] to wipe every balance.
  keep-currencies:
    - credits
# Pickaxe types X-Prison treats as prison pickaxes. Enchants, Pickaxe Levels,
# Pickaxe Quality, Pickaxe Skins, AutoSell, AutoMiner and Mining Stats only
# work on the materials listed here. Add or remove any pickaxe you like.
supported-pickaxes:
  - DIAMOND_PICKAXE
  - NETHERITE_PICKAXE
# Worlds where X-Prison does nothing at all. In these worlds mining behaves exactly as
# it does with the plugin uninstalled: vanilla pickaxes break blocks normally, no enchant
# triggers, no blocks are credited, nothing is auto-sold or auto-collected, no pickaxe XP,
# no mining stats, and no quest / battle pass / milestone progress.
#
# Use this for survival, plot, creative or hub worlds on a multi-world server. Names are
# case-insensitive. Leave empty to keep X-Prison active everywhere.
#
# This is wider than 'disabled-worlds' in enchants.yml, which only switches enchants off.
disabled-worlds: []
# One menu collecting every personal on/off switch a player has, so they don't
# have to remember a different command for each one. Modules and addons register
# their own switches here, so anything you install shows up automatically.
toggles-menu:
  command-aliases:
    - toggles
    - settings
  title: '<gradient:#FFD700:#FFA500>Your Settings</gradient>'
  rows: 3
  slots: [10, 11, 12, 13, 14, 15, 16]
  state-on: '<green><bold>ON</bold></green>'
  state-off: '<red><bold>OFF</bold></red>'
  # Placeholders: %toggle% (its name), %state% (the two strings above)
  item:
    material-on: LIME_DYE
    material-off: GRAY_DYE
    name: '<white>%toggle%: %state%'
    lore:
      - ' '
      - '<italic:false><gray><italic>(( Click to switch ))</italic></gray>'

# The YES / NO buttons of every confirmation menu (rebirth, gang disband, clear history, ...).
# Each takes material, name, lore, glow, custom_model_data, item_model and tooltip_style.
confirm-gui:
  confirm:
    material: LIME_STAINED_GLASS_PANE
    name: '<green><bold>YES'
    lore: []
  cancel:
    material: RED_STAINED_GLASS_PANE
    name: '<red><bold>NO'
    lore: []

# /xprison language - lets every player pick the language they read X-Prison in (permission
# xprison.language, everyone by default). The choice is stored in the database. "Server default"
# follows 'language' at the top of this file, also after you change it.
language-menu:
  # Extra stand-alone commands that open this menu, e.g. [language, lang]. Empty = only
  # /xprison language, so the menu never clashes with another plugin's /language.
  command-aliases: []
  title: '<gradient:#FFD700:#FFA500>Language</gradient>'
  rows: 3
  # Languages fill these slots in the order they are listed by /xprison language list. Languages
  # beyond them, or without a slot of their own below, take the next free slot of the menu.
  slots: [12, 13, 14, 15, 16]
  # Placeholders in both items: %language% (its name), %state% (one of the two strings below)
  state-selected: '<green>✔ Selected'
  state-available: '<italic:false><gray><italic>(( Click to select ))</italic></gray>'
  server-default:
    slot: 10
    material: COMPASS
    name: '<yellow>Server default <dark_gray>(<white>%language%</white>)'
    lore:
      - '<gray>Read X-Prison in the language'
      - '<gray>this server uses.'
      - ' '
      - '%state%'
  item:
    material: BOOK
    material-selected: ENCHANTED_BOOK
    name: '<white>%language%'
    lore:
      - ' '
      - '%state%'
  # Optional look per language code - any of slot, material, material-selected, name, lore,
  # glow, custom_model_data, item_model. Missing keys are taken from 'item' above.
  # languages:
  #   de:
  #     slot: 13
  #     material: YELLOW_BANNER
  #     name: '<yellow>Deutsch'
  languages: {}
  messages:
    # %language% = the language the player reads now
    changed: '<gradient:#FFFF00:#FFD700:#FFA500><bold>LANGUAGE</bold></gradient> <dark_gray>»</dark_gray> <white>You now read X-Prison in <yellow>%language%</yellow>.'
    server-default: '<gradient:#FFFF00:#FFD700:#FFA500><bold>LANGUAGE</bold></gradient> <dark_gray>»</dark_gray> <white>You now follow the server language: <yellow>%language%</yellow>.'
    # %code% = what the player typed, %languages% = the codes they can use
    unknown: '<gradient:#FFFF00:#FFD700:#FFA500><bold>LANGUAGE</bold></gradient> <dark_gray>»</dark_gray> <white>Unknown language <yellow>%code%</yellow>. Available: <yellow>%languages%</yellow>'

# A short summary shown a few seconds after a player joins, listing only the things
# actually waiting for them. If nothing is waiting, nothing is sent.
welcome-back:
  enabled: true
  # Seconds to wait after joining, so the summary is not buried by join spam.
  delay-seconds: 3
  header: '<gradient:#FFD700:#FFA500><bold>WELCOME BACK</bold></gradient> <dark_gray>»</dark_gray> <white>You have things waiting:'
  lines:
    daily-reward: '<gray> • <white>Your daily reward is ready - <yellow>/daily'
    quests: '<gray> • <white><yellow>%amount%</yellow> finished quest(s) to claim - <yellow>/quests'
    autominer: '<gray> • <white><yellow>%time%</yellow> of AutoMiner time left - <yellow>/autominer'

# Colours for every progress bar the plugin draws (rank, prestige, pickaxe level,
# battle pass, and the %..._progress_bar% placeholders). Raw MiniMessage - any
# tag works, including hex like <#55ff55> and gradients.
progress-bar:
  filled-color: '<green>'
  empty-color: '<dark_gray>'
# Aliases for main command
main-command-aliases:
  - xprison
  - prison
# Plugin prefix, usable via PAPI %xprison_prefix%, can be used across all messages
prefix: "<dark_gray>[</dark_gray><gradient:#f7b733:#fc4a1a><bold>X-PRISON</bold></gradient><dark_gray>]</dark_gray> <gray>»</gray> "
# How often (in minutes) all online player data is saved to the database as a safety checkpoint.
# Set to 0 to disable the periodic save entirely.
player-data-save-interval: 5
# Set to true once initial setup has been completed via /xprison setup
setup-completed: false
# Lets a menu be opened on another player's screen, which is how NPC plugins (Citizens, ZNPCs, ...)
# hook into X-Prison menus - point the NPC at a console command such as 'blackmarket open %player%'.
# Commands without sub-commands take the player directly:  /rankgui <player>, /daily <player>
# Commands with sub-commands use the 'open' keyword:        /battlepass open <player>, /gang open <player>
# The menu opens for the named player using their own data, and stays fully interactive for them.
# Requires the 'xprison.menu.other' permission - the console always has it, so NPCs work out of the box.
# Setting open-for-others to false disables the feature and answers with the no_permission message.
menus:
  open-for-others: true
  messages:
    # Sent when the console runs a menu command without naming a player.
    players_only: '<gradient:#FFFF00:#FFD700:#FFA500><bold>PRISON</bold></gradient> <dark_gray>»</dark_gray> <white>This command can only be used by a player - name a player to open the menu for them.'
    # Sent when the sender may not open menus for other players.
    no_permission: '<gradient:#FFFF00:#FFD700:#FFA500><bold>PRISON</bold></gradient> <dark_gray>»</dark_gray> <white>You do not have permission to open menus for other players!'
    # Sent when the named player is not online. Placeholders: %player%
    player_not_online: '<gradient:#FFFF00:#FFD700:#FFA500><bold>PRISON</bold></gradient> <dark_gray>»</dark_gray> <white>Player <yellow>%player% <white>is not online!'
    # Confirmation sent to a player who opened a menu for somebody else. Placeholders: %player%, %menu%
    # The console never receives this, so NPC clicks do not spam the log. Leave empty to disable.
    opened_for: '<gradient:#FFFF00:#FFD700:#FFA500><bold>PRISON</bold></gradient> <dark_gray>»</dark_gray> <white>Opened the <yellow>%menu% <white>menu for <yellow>%player%<white>.'
```