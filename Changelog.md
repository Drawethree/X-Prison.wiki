# X-Prison Changelog

---

## X-Prison 2026.3.16.3 — Fixes + display-name placeholders (2026-12-03)

Drop-in over 2026.3.16.2. No config changes required; `mine-names:` in [mines.yml](mines.yml) is optional.

- **Fixed:** custom enchants with capital letters ("Drill", "Meteor") could not be registered again
  after being unregistered, for example on an add-on reload.
- **Fixed:** MiniMessage negation tags such as `<!italic>` showed up as literal text in item names and
  messages (e.g. bomb names in [bombs.yml](bombs.yml)). They now turn the decoration off.
- **Fixed:** H2 logged "Index ... already exists" to `playerdata.trace.db` on every startup, so the file
  kept growing. You can delete an oversized `playerdata.trace.db` while the server is stopped.
- **New:** `-s` (silent) on `/<currency> set` and `/<currency> remove`, as on `give`. See [Currencies](Currencies).
- **New:** `max(a, b)` and `min(a, b)` in every formula, e.g. `max(1, floor(level / 30))`. See
  [Creating Custom Enchants](Creating-Custom-Enchants).
- **New:** `%booster_name%` in the boosters `received` message. See [Boosters](Boosters).
- **New:** mine display names via `mine-names:` and `%mine_name%`. See [Mines](Mines).

## X-Prison 2026.3.16.2 — Confirm-screen item name 🆕 (2026-12-03)

Drop-in over 2026.3.16.1, no config changes required.

- **New:** the info item in the middle of the prestige, rebirth and Lost Items delete confirm screens
  can have its own name: `first-prestige-confirm.item-name` in [prestiges.yml](prestiges.yml),
  `confirm.item-name` in [rebirths.yml](rebirths.yml) and `gui.delete-confirm-item-name` in
  [lost-items.yml](lost-items.yml) (supports `%amount%`). Useful when menu titles use resource-pack
  font glyphs for textured backgrounds, which otherwise also drew inside the item's tooltip. Left
  unset, the item keeps using the title as before.

## X-Prison 2026.3.16.1 — Player data kept on a second login (2026-12-01)

Drop-in over 2026.3.16.0, no config changes.

- **Fixed:** logging in again while the old session was still online ("You logged in from another
  location") reset rank, prestige, rebirth, blocks broken and AutoMiner time to the starting values,
  and the reset was then saved. Battle Pass, Quests, Daily Rewards, Milestones, boosters,
  multipliers, language and settings could also lose recent progress. The new session now keeps the
  live data of the old one.
- **Fixed:** reconnecting right after leaving no longer loads data before the leave save has finished.
- **Fixed:** a save running just as a player leaves can no longer write starting values over their data.
- **Fixed:** if one module fails to save a leaving player's data, the other modules still save theirs.

## X-Prison 2026.3.16.0 — Lost Items 🆕 (2026-11-25)

- **New: [Lost Items](Lost-Items)** (`/lostitems`, [lost-items.yml](lost-items.yml)). Bombs, boosters
  and pickaxes that do not fit in a player's inventory are kept for them instead of being dropped on
  the ground or lost. Players claim, filter, sort and delete them in a menu; staff open anyone's
  storage with `/lostitems <player>` (`xprison.lostitems.others`).
- **New:** `/bombs give` and `/boosters give` work for offline players - the items wait in Lost Items.
- **Fixed:** `/bombs give` deleted bombs that did not fit; items kept on death and returned on
  respawn were deleted when the inventory was full; a soulbound pickaxe returned to an offline owner
  was lost on a restart; a bomb handed back to an offline player was lost.
- **Fixed:** `/bombs give` with an amount of 0 or less now says "Invalid amount!".
- **API 1.10:** `XPrisonAPI#getLostItemsApi()` - `give(player, item, source)` and
  `deliver(uuid, item, source)` for add-ons.
- Season reset: new `lost_items` entry, wiped by default.

## Addons — Lost Items support 🆕 (2026-11-25)

Items these add-ons hand out now go to the player's [`/lostitems`](Lost-Items) when the inventory is
full, instead of being dropped on the ground or refused. All of them still run on older cores: below
X-Prison 2026.3.16.0, or with the Lost Items module off, overflow is dropped at the player's feet.

- **Pets 1.5.0** - pets and Pet Eggs from `/petsadmin give` / `give-egg`, hatching and fusing.
- **Lucky Blocks 1.2.0** - new `drop.on-inventory-full: LOST_ITEMS`, the default for new installs
  (existing `luckyblocks.yml` files keep `DROP`). `/luckyblocks give` stores overflow too.
- **Crystals 1.3.0 / Attachments 1.3.0** - `give --item` (and `/attachments slots`) no longer fail on
  a full inventory; what does not fit is stored. Withdrawing from the pouch still needs a free slot.
- **Shop 1.1.1 / Black Market 1.3.1** - the rare leftover after a paid purchase is stored instead of
  dropped. Purchases are still refused up front when there is no room.
- **XPrisonArmors 2.2.1** - armor pieces from `/armors give`, set claims and armor returned on respawn.
- **X-Robots 1.3.1** - robots from `/robotsadmin give`. Robots used to be dropped whenever the inventory
  had no empty slot.
- **Dashboard 1.7.5** - **Give Pickaxe** on a full inventory deleted the pickaxe; it is now stored.
- **X-Warden 1.1.1** - a quarantined item restored to a full inventory is stored instead of dropped.

## X-Prison 2026.3.15.3 — Quest farming fix, bomb particles 🆕 (2026-11-25)

- **Fixed:** `EARN_CURRENCY` quests could be completed by moving currency around (withdraw + redeem a
  note, `/pay` to an alt, refunds). New `earn-currency-ignored-causes` in [quests.yml](quests.yml),
  default `[PAY, REDEEM, REFUND]`; use `[]` for the old behaviour. See
  [Quests](Quests#what-counts-as-earned-currency).
- **New: `explode_particle` / `explode_particle_count`** per bomb in [bombs.yml](bombs.yml) - choose
  the explosion particle (default `EXPLOSION_EMITTER`, `NONE` = off). See [Bombs](Bombs).
- **Fixed:** lowering `global-max` in [multipliers.yml](multipliers.yml) now also caps a global
  multiplier that is already running, as `player-max` already did.
- **Fixed:** fresh installs now get the `custom-currency-enchant.json` example (Currency Finder) in
  the enchants folder. Existing servers are left untouched.

## X-Prison 2026.3.15.2 — Default pickaxe skin, custom YES / NO buttons, gang rename fix 🆕 (2026-11-23)

- **New: `first-join-pickaxe.skin`** in [enchants.yml](enchants.yml) - the starter pickaxe arrives with
  that skin equipped, boosts included, even without the skin's permission. See
  [Pickaxe Skins](Pickaxe-Skins#default-skin-for-new-players).
- **New: `confirm-gui`** in [config.yml](config.yml) - change the material, name, lore and look of the
  YES / NO buttons in every confirmation menu. Translated for German, Spanish, French and Portuguese
  readers.
- **Fixed:** the NO button had a doubled colour code in its name.
- **Fixed:** the gang menu's **Rename** button only threw an error in the console. It now asks for
  the new name in chat (type `cancel` to keep the old one; the prompt expires after 60 seconds).
  New messages `gang-rename-prompt` / `gang-rename-cancelled` in [gangs.yml](gangs.yml) replace
  `gui.rename-sign`. ProtocolLib is no longer involved.
- **Fixed:** gang chat no longer forwards chat messages another plugin has already cancelled.
- **Fixed:** the quest reroll button showed a literal `%cooldown%` instead of the time left.
- **Fixed:** `/gang` tab-completion showed the same list (`add, disband, join, kick, ...`) at every
  argument, so `/gang admin add <TAB>` never offered player or gang names. Suggestions now fit the
  argument being typed, are filtered by what you have typed, and admin-only subcommands are hidden
  from players without the permission.

## X-Prison 2026.3.15.1 — Every addon speaks every player's language 🆕 (2026-11-01)

- **New: addon translations.** Shop, Pets, Black Market, Events, Casino, Coinflip, Crystals, Lucky
  Blocks, Raffle, Bosses, Player Vaults, Momentum, Attachments and every addon enchant now ship German,
  Spanish, French and Brazilian Portuguese and follow each player's `/xprison language`. Your edited
  lines always win; override any line in `plugins/X-Prison/lang/addons/<Addon>/<language>/<file>`.
  Mistakes in those files are reported in the console, prefixed `Translations:`. See
  [Translations](Translations#addons). **Update the core before the addons.**
- **New:** currency names inside addon messages are shown in the reader's language.
- **New for developers:** `XPrisonLanguageAPI#localize` / `#localizeJson`, `AddonResources`,
  `XPrisonCurrency#getDisplayName(String)` and per-player enchant lines - see
  [Translating your addon](Developer-API#translating-your-addon).
- **Fixed:** an area enchant with a separate payout line (Cluster Bomb) could report its payout with
  its "bomb armed" announcement.

## X-Prison 2026.3.15.0 — Translations: German, Spanish, French, Portuguese, picked per player 🆕 (2026-10-25)

- **New: `language` in [config.yml](config.yml)** - `de`, `es`, `fr` or `pt_br`. Chat messages, every
  player menu, item names and lore and all built-in enchants are translated. Text you edited yourself
  is never replaced and your files stay in English on disk. See [Translations](Translations).
- **New: `/xprison language`** (alias `/xprison lang`) - each player chooses the language they read X-Prison in:
  English, Deutsch, Español, Français or Português, or **Server default**, which follows `language:`
  in [config.yml](config.yml). Messages, titles, menus, item lore, enchant names, quests, Battle Pass,
  rewards and the X-Prison placeholders all follow the player's choice; broadcasts reach each player
  in their own language. Pickaxe lore is redrawn the moment a player switches. The console, holograms
  and admin tools stay in the server language. Permission `xprison.language` (everyone by default);
  menu settings under `language-menu:` (per-language icons, optional stand-alone aliases);
  `enabled-languages` in [config.yml](config.yml) picks which languages players see. See [Translations](Translations).
- **New: your own languages and translations** in `plugins/X-Prison/lang/` - change any line of a
  bundled translation or add a new language (`pl: Polski`); your lines always win.
  `/xprison language export <code>` gives you a starting point, mistakes are reported in the console.
  See [Translations](Translations#your-own-languages-and-translations).
- **New:** the words the Battle Pass, daily reward and gang menus fill in (Premium/Free, Yes/No,
  Online/Offline, Owner/Member, ...) and the gang Rename sign are configurable under `gui.labels` and
  translated.
- **New for developers:** the [Language API](Developer-API#language-api) and `PlayerLanguageChangeEvent`;
  area enchants can send their proc message per player.
- **Fixed:** `TRIGGER_ENCHANT` quest filters never matched (the enchant name kept its colour tags); a
  filter now matches the enchant id or its plain name.
- **Fixed:** enchant files with accented characters were misread on Windows servers.
- **Fixed:** placeholders of a disabled module (e.g. `%xprison_autominer_tier%` with the AutoMiner off)
  threw a console error on every scoreboard refresh - they now show nothing. `%xprison_prestige_progress_bar%`
  works with the Ranks module off.
- **Fixed:** the no-permission messages of several commands (e.g. `/maxrankup`, `/maxprestige`,
  `/sellall`, `/unsoulbind`) and the "cannot be disenchanted" click message showed raw formatting tags.
- **Fixed:** customised lists in a config (e.g. the gang help menu and gang info/top formats) could
  be replaced by the defaults after X-Prison added a new option to that file. Your lists now always
  stay as you wrote them.

## X-Prison 2026.3.14.1 — Season Reset keeps Credits (2026-10-24)

- **Fixed: the season reset wiped Credits.** The Currency balances entry now keeps every currency in
  the new `season.keep-currencies` list in [config.yml](config.yml) - `credits`, the store currency,
  by default - and wipes the rest. The menu shows what is kept and counts only the balances it removes.
  `keep-currencies: []` wipes every balance. See [Season Reset](Season-Reset).

## X-Prison 2026.3.14.0 — Season Reset you can trust 🆕 (2026-10-24)

- **New: choose what a season reset wipes.** The SEASON RESET button in `/xprison` opens a menu with
  one entry per kind of data and how many records it would remove. History and Boosters are kept
  unless you tick them. Console: `/xprison season list|dryrun|reset confirm`, with
  `--include=a,b`. See [Season Reset](Season-Reset).
- **New: `season:` block in [config.yml](config.yml)** with `max-online-players` (refuses while other
  players are online by default), `roll-battlepass` and `%xprison_season_id%` / `%xprison_season_name%`
  / `%xprison_season_start%`.
- **Fixed: the old reset could bring data back.** It never cleared memory, so data of players online
  (or who had just quit) was saved back. Gangs kept working until a restart, global multipliers were
  written back on stop, and Milestone progress was never reset.
- New API: `XPrisonAPI#getSeasonApi()` and `SeasonResetParticipant`, so addons can join the reset.

---

## X-Prison 2026.3.13.0 — Boosters 🆕 (2026-10-23)

- **New: [Boosters](Boosters).** Personal, time-limited booster items for a currency or Battle Pass XP,
  made for your webstore. A second booster queues instead of replacing the first, boosters only count
  down while the player is online and survive restarts. `/boosters activate` works for offline players.
- **Changed:** Battle Pass personal boosters now persist when the Boosters module is on, and
  `player-max` caps a personal multiplier and booster together, including multipliers set before you
  lowered the limit.

---

## X-Prison 2026.3.12.0 — Leaderboards 🆕 (2026-10-23)

- **New: [Leaderboards](Leaderboards).** `/top` menu with player heads for every currency, blocks,
  ranks, prestiges, rebirths, AutoMiner time and gangs; DecentHolograms boards via
  `/xprison leaderboard create`; `%xprison_lb_<board>_<position>_name%` placeholders; an API for addon
  boards.

---

## X-Prison 2026.3.11.3 — Economy safety 🔧 (2026-10-23)

- **Fixed: AutoMiner tier upgrades were free** for players who could not afford them.
- **Fixed: a broken or overflowing enchant cost formula made those levels free.** They now show `∞`,
  cannot be bought and are reported at startup and by `/xprison lint`.
- **Fixed: purchases could cost less than their price** when something else spent the money at the same
  moment (enchants, Buy Max, rankup, prestige, quality, quest reroll, `/pay`).
- **Fixed: currency note withdrawals** could create notes worth more than the balance, and claimed
  success with a full inventory (new message `withdraw_inventory_full`).

---

## X-Prison 2026.3.11.2 — Item models & tooltip styles 🆕 (2026-10-21)

- **New: `item_model` and `tooltip_style` on every configurable item.** Anything that takes
  `custom_model_data` now also takes these two keys. They accept namespaced keys straight from your
  ItemsAdder, Nexo or Oraxen pack, e.g. `tooltip_style: 'nexo:legendary'`. Works on GUI items, enchant
  icons (`"itemModel"` / `"tooltipStyle"` in the JSON), pickaxe skins, the first-join pickaxe, bombs,
  currency notes and milestone icons. Needs a 1.21.3+ server; older servers ignore the keys. New API
  getters: `getItemModel()` / `getTooltipStyle()`. See [Item Models & Tooltips](Item-Models-and-Tooltips).
- **Fixed: bomb `custom_model_data` was ignored.** The value under a bomb's `item:` section in
  [bombs.yml](bombs.yml) is now applied.

---

## X-Prison 2026.3.11.1 — Pickaxe Settings & upgrade button placeholders 🆕 (2026-10-21)

- **New: Enchant Sounds toggle in Pickaxe Settings.** Players can mute enchant proc sounds per
  pickaxe (Explosive, Layer, Prism Break, Laser Beam). The enchants keep working and their particles
  still play. `pickaxe_settings.sounds_toggle` (slot 32) and `default-states.enchant-sounds`. New API:
  `XPrisonEnchantsAPI#isEnchantSoundEnabled`. See [Pickaxe Settings](Pickaxe-Settings).
- **New: Reset Mine on Pickaxe Drop toggle (X-PrivateMines).** With X-PrivateMines 2026.4.0.5+
  installed, players can turn off its drop-key (Q) mine reset for their pickaxe.
  `pickaxe_settings.mine_reset_hotkey_toggle` (slot 34) and `default-states.mine-reset-hotkey`. New
  API: `XPrisonEnchantsAPI#isMineResetHotkeyEnabled`.
- **New: `%chance%`, `%next_chance%` and MAX `%cost%` in enchant upgrade buttons.** `%next_chance%`
  is the chance at the button's `%to_level%`. On the MAX button, `%cost%` is the total price up to
  max level (`∞` for unlimited enchants). See [Enchants](Enchants#upgrading--the-enchant-upgrade-menu).
- **Fixed: small activation chances showed trailing zeros.** Chances below 1% showed as `0.50000%`
  instead of `0.5%`. They now drop trailing zeros everywhere `%chance%`, `%next_chance%` and
  `%base_chance%` are used.
- **Fixed: filler glass showed its item name** ("Gray Stained Glass Pane") in the enchant, upgrade,
  Pickaxe Settings, Enchant Notifications, disenchant, pickaxe-slot, admin enchant and Pickaxe
  Quality menus.

---

## X-Prison 2026.3.11.0 — Pickaxe level-up title 🆕 (2026-10-18)

- **New: on-screen title when a pickaxe levels up.** Players now see *PICKAXE LEVEL UP* with a
  subtitle showing the jump (*Level 41 » 42*), on top of the existing chat message. It shows once per
  level-up even when one burst of exp skips several levels. Configure it under `level-up.title` in
  [pickaxe-levels.yml](pickaxe-levels.yml): `enabled`, `title`, `subtitle` and `fade-in` / `stay` /
  `fade-out` in seconds, with MiniMessage, PlaceholderAPI, `%level%` and `%previous_level%`. On by
  default, and existing servers get it automatically on the next restart. See
  [Pickaxe Levels](Pickaxe-Levels).

---

## X-Prison 2026.3.10.6 — Gang help fixes 🔧 (2026-10-11)

- **Fixed: `/gang` showed nothing to players without a gang.** Typing `/gang` or `/gangs` with no
  arguments opens the gang panel for gang members, but everyone else got no response at all. They now
  see the gang help menu. See [Gangs](Gangs).
- **Fixed: admins never saw the gang admin help menu.** `/gang help` showed staff with the gangs admin
  permission the regular help menu twice instead of `gang-admin-help-menu` from [gangs.yml](gangs.yml).
  No config changes.

---

## X-Prison 2026.3.10.5 — Minecraft 26.3 support 🆕 (2026-10-04)

- **Fixed: custom heads failed on Minecraft 26.3.** Mojang renamed parts of its login library in
  26.3, and the bundled head library still asked for the old names. Every custom-texture head failed
  to build: the `skull cache` startup step failed, menu items and rewards using a custom head errored,
  and the [Lucky Blocks](Lucky-Blocks) and [Pets](Pets) addons refused to enable. Heads now work on
  26.3 and on every older version. No config changes.
- Running Paper 26.3? Update WorldEdit/FastAsyncWorldEdit and WorldGuard to builds that support
  26.3 as well - X-Prison needs WorldGuard to load.

---

## X-Prison 2026.3.10.4 — Battle Pass premium fix 🔧 (2026-09-18)

- **Fixed: `/bp setpremium` logged `BattlePassPremiumChangeEvent may only be triggered synchronously`**
  on Paper servers. The premium status was still saved correctly - only the event that lets addons
  react to the change was lost. It now fires on the main thread. See [Battle Pass](Battle-Pass).

---

## X-Prison 2026.3.10.3 — Bombs no longer count as blocks broken 💣 (2026-09-17)

- **Changed: blocks destroyed by a bomb no longer count towards blocks broken by default.** Since
  2026.1.0 every block a bomb cleared was credited to the player's blocks-broken counter, so a single
  Mega bomb advanced block rewards, quests and the Momentum streak by thousands of blocks, while the
  AoE enchants (Explosive, Nuke, Layer, …) never did. Bombs now follow the enchants.
- New key in [bombs.yml](bombs.yml), `count-blocks-broken: false`. Set it to `true` to keep the
  previous behaviour. The key is added to existing configs automatically.
- Selling, inventory collection, lucky blocks and mine-reset progress are unaffected either way.
  See [Bombs](Bombs).

---

## Addons & Dashboard — one clock everywhere 🕒 (2026-09-17)

Companion releases to X-Prison 2026.3.10.2: every addon that shows a countdown, a date or a time
unit now renders it through the new `XPrisonAPI#getTimeApi()`, so the `time:` section in the core's
[config.yml](config.yml) is the only place a server owner sets a zone or translates `d/h/m/s`.
All of these require X-Prison 2026.3.10.2 or newer.

- **Events 1.0.5** — bossbar, `/events` and `%time%` countdowns use the global labels. **Update
  together with the core:** 1.0.4 used an internal core helper that 2026.3.10.2 removed and logs
  an error every bossbar tick on the new core.
- **Black Market 1.2.0** — `schedule.timezone` and the `time-format` label keys are gone (only
  `time-format.unknown` stays); `open-at` windows run in the global zone. Leftover keys log one
  console line. See [Black Market](Black-Market).
- **Coinflip 1.0.2** — lobby age and exclusion wait use the global labels.
- **Dashboard 1.7.2** — *Settings → General → Time & dates* card (zone validated in the browser
  with a live "now in that zone" preview, label previews, 400 on an invalid zone or pattern); the
  Daily Rewards and Quests pages lost their own zone fields; Settings and the Daily Rewards /
  Quests / Battle Pass settings tabs use the full width; version under the logo. See
  [Dashboard](Dashboard).
- **OP Prison Server Setup 1.1.2** — both editions ship the new `time:` section and drop the
  per-file zones; the With Plugins edition carries the current core and addon jars.

---

## X-Raffle — Upcoming New addon: timed ticket raffles 🎟️ (NOT RELEASED)

- **New premium addon.** Players buy tickets into a shared pool; when the round timer ends one ticket
  is drawn at random, the winner receives a configurable share of the pool (70 % out of the box) and
  the rest is destroyed — a currency sink with a jackpot. See [X-Raffle](Raffle).
- **One jar, two ways to run it:** as an X-Prison addon (`plugins/X-Prison/addons/`, X-Prison
  currencies and database) or as a standalone Paper plugin (`plugins/`, Vault economy, its own H2 or
  MySQL storage).
- **Rounds run themselves** on a time-of-day schedule (`schedule.bands`: 1h from 15:00, 2h from
  19:00, 3h overnight by default, read in the global `time.timezone`) with a break between rounds.
  Quiet rounds are extended instead of drawn until a minimum ticket count or an extension cap is hit.
- **Menu:** rules paper, buy emerald (left-click 1, right-click 10, shift-click the maximum with a
  confirmation), a live "Current Raffle" item with pool, winner's share, your tickets, win chance,
  sold/capacity, time left and next-round countdown, and a winners history of player heads.
- **Limits:** price, capacity and per-person cap; accounts buying from the same connection share
  one cap (`limits.count-alts-by-ip`), with `xraffle.bypass.alts` / `.bypass.limit`.
- **Announcements** for round open, reminders, extensions, sold out, winner (broadcast + title to
  everyone, personal title to the winner), no winner and cancellations — every one toggleable.
- **Admin:** `/raffle start|draw|cancel|extend <time>|info|history|give|take|reload`; `/xprison reload`
  reloads it too (addon). PlaceholderAPI expansion `xraffle` (`xprisonraffle` works as an alias).
- **Crash safe:** tickets are stored before a purchase is final; a round that
  ended while the server was down is drawn on the next start.
- Requires X-Prison `2026.3.10.2` as an addon (its default currency is `credits`, which 2026.3.10.2
  ships), or Paper 1.21+ with Vault and an economy plugin standalone.

---

## X-Prison 2026.3.10.2 — Credits currency, global time settings & skin status lines ✪ (2026-09-16)

- **Added: `time:` section in `config.yml`** — one global `timezone`, `date-format`,
  `duration-units` (short countdown labels) and `unit-names` (full unit names) for the whole
  plugin. See [config.yml](config.yml).
- `time.timezone` now drives the daily reward reset, daily/weekly quest resets, Battle Pass season
  start/end and its daily mining-XP cap (both previously stuck on the JVM zone), every date shown
  in a menu and the plugin's own log files (line timestamps, session header, daily rollover,
  `/xprison logs dump` names).
- Countdowns, cooldowns and unit names are translatable: `/multiplier`, `/autominer give` and the
  AutoMiner `%timeunit%` placeholder no longer leak raw English `MINUTES`.
- **Removed keys:** `timezone` in `dailyrewards.yml`, `rotation.timezone` in `quests.yml`,
  `gui.format.duration` in `milestones.yml`. Leftover values are ignored with one console line
  pointing to `config.yml`.
- **Changed:** AutoMiner remaining time (`/autominer`, `%xprison_autominer_time%`) omits zero units
  like every other countdown — `0d 0h 5m 0s` is now `5m`. `/history` dates drop milliseconds
  unless `time.date-format` says otherwise.
- **Fixed:** the gang invites menu showed invite times on a 12-hour clock with no AM/PM marker, and
  `00:00:00` for every invite loaded after a restart. Both fixed.
- **API 1.10:** new `XPrisonAPI#getTimeApi()` — see [Developer API](Developer-API#time-api-110).
- **Added: Credits ship as a default currency** in `currencies.yml`, next to Money, Tokens and
  Gems. Players start with `0` and nothing in the plugin is priced in credits - they are the
  premium / store currency, paid out by `/credits give`, store commands, votes or crates.
- Same `/credits balance|pay|withdraw|top` commands, `%xprison_currency_credits_*%`
  placeholders, leaderboard, multiplier caps and dashboard editing as every other currency.
  Physical note is a Nether Star; prefix `✪`; transferable.
- Existing servers are not changed - the currency list is never touched by the config updater.
  Paste the `credits:` block from [currencies.yml](currencies.yml) to add it; both setup bundles
  include it.
- **Added: skins in `/skins` now show whether they are locked, unlocked or equipped**, the way the
  enchant menu shows *Locked / Unlocked Enchant*. New `skins-gui.skin-item` template in
  `pickaxe-skins.yml` with `name`, `lore`, a `status` block (full line for the lore) and a
  `status-tag` block (short tag shown in the item name), each with `locked` / `unlocked` /
  `equipped`.
- The item stays the player's pickaxe with the skin's custom model data and full description, so
  players always see what a locked skin offers.
- Placeholders `%skin%`, `%skin_id%`, `%status%`, `%status_tag%`; a lore line containing
  `%description%` expands to the skin's description lines.
- The config updater adds the section to existing configs, keeping the previous look plus the
  status line; both setup bundles ship it.
- Fixed: a skin entry without a `permission` key no longer errors on click — it is unlocked for
  everyone.

---

## X-Prison 2026.3.10.1 — Skins boost procs & XP ⛏️ (2026-09-16)

- **Added: Pickaxe Skins can now boost enchant procs, pickaxe XP and Battle Pass XP.** Three new
  optional keys sit next to `multipliers` in every skin entry of `pickaxe-skins.yml`:
  `enchant-proc-multiplier`, `pickaxe-exp-multiplier` and `battlepass-xp-multiplier`.
- `enchant-proc-multiplier` scales the proc chance of every chance-based enchant on the pickaxe —
  block-break enchants and the reward-multiplier enchants rolled on payouts (Token Merchant,
  Second Hand, …), addon enchants included. Capped at 100%.
- `pickaxe-exp-multiplier` scales pickaxe XP from every mining source (manual, area enchants,
  Auto Miner, addon sources); API and `/pickaxelevel` admin grants are never scaled.
- `battlepass-xp-multiplier` scales Battle Pass XP from mining, like Pickaxe Quality tiers do.
- All three stack multiplicatively with Pickaxe Quality and the Multipliers module. A missing key
  or `1.0` means no boost, so existing configs keep working unchanged.
- Heads-up: a skin that still uses the shipped id `plasma` gets the three new keys filled in from
  the defaults (`1.1` / `1.25` / `1.1`) by the config updater on first start — set them to `1.0`
  if you don't want it boosted. Skins with any other id are left untouched.
- The shipped `plasma` skin and both setup bundles define the new keys with matching lore.
- Skin currency multipliers now apply in exact decimal math on OP-scale payouts.
- Developers (**API 1.10**): `PickaxeSkin#getEnchantProcMultiplier()`, `#getPickaxeExpMultiplier()`,
  `#getBattlePassXpMultiplier()`.

---

## X-Prison 2026.3.10.0 — `/xprison reload` reloads addons ✨ (2026-09-15)

- **Added: `/xprison reload` now reloads addons too.** It used to reload only the core modules,
  leaving every addon on its old config until you ran its own reload command or restarted. It now
  reloads all enabled addons right after the modules, and the console summary gained an
  `Addons : x/y reloaded` line so a broken addon config is reported like a broken module.
- **`/xprison reload <Addon>`** reloads a single addon by name (`/xprison reload Pets`), with tab
  completion. Module names keep working as before.
- **Addons Manager:** shift-click an addon to reload it.
- **Fixed:** modules with a space in their name (`Auto Miner`, `Auto Sell`, `Mining Stats`,
  `Pickaxe Levels/Quality/Skins`) could never be reloaded individually. `/xprison reload AutoMiner`
  and `/xprison reload Auto Miner` both work now.
- Enchant addons (Drill, ClusterBomb, Vanguard, …) were already covered — the enchants module
  re-reads every registered enchant's JSON — so nothing changes for them.
- Addons opt in through the new `XPrisonAddon#onReload()` hook (**API 1.10**); older addon builds
  still load and are simply skipped. Update to: Pets 1.3.1, Shop 1.0.2, Black Market 1.1.1,
  Events 1.0.4, Momentum 1.2.1, Coinflip 1.0.1, Lucky Blocks 1.0.1, Discord Sync 2.0.1,
  Casino 1.0.1, Player Vaults 1.0.1, Crystals 1.0.1.
- Developers: `XPrisonAPI#reloadAddon(String)` exposes the same reload programmatically.

---

## X-Prison 2026.3.9.2 — Gang placeholders & menu titles 🔧 (2026-09-15)

- **Fixed: `%xprison_gang_name%` showed MiniMessage tags.** `%xprison_gang_name%` and
  `%xprison_gang%` handed the raw `gangs.yml` placeholder text (`<yellow>%gang%`) to PlaceholderAPI,
  so scoreboards, tab lists and DeluxeMenus items printed `<yellow>Gang` instead of a coloured name.
  Both now render to legacy colour codes the way `%xprison_rank%` and `%xprison_prestige%` always
  have. The same fix covers `%xprison_prefix%`, `%xprison_battlepass_season%`,
  `%xprison_pickaxe_quality_name%` and the per-currency `display_name` / `prefix` / `suffix`
  placeholders.
- **Fixed: gang menus showed their titles as literal text.** The `/gang` panel, Manage Members,
  Manage Invites and the disband confirmation displayed a MiniMessage title such as
  `<gradient:#ff0000:#ff5555><bold>GANG PANEL</bold></gradient>` verbatim. They now render titles
  like every other X-Prison menu.
- Nothing else changes — drop-in over 2026.3.9.1.

---

## X-Prison 2026.3.9.1 — X-PrivateMines menu fix 🔧 (2026-09-14)

- **Fixed: console errors on every click inside an X-PrivateMines menu.** With Crystals or
  Attachments installed, each click in a `/pmine` menu printed a `ClassCastException` about
  `open-gui` — both plugins tracked "which menu is open" under the same key on the player. The keys
  are namespaced now; pair with **X-PrivateMines 2026.4.0.1**, the fix is on both sides.
- Nothing else changes — drop-in over 2026.3.9.0.

---

## X-Prison 2026.3.9.0 — 7 new enchants ⛏️ (2026-09-13)

- **Second Hand** and **Sixth Hand** (GEMS) — a chance to *virtually* mine 1 and 6 extra blocks.
  The blocks are priced, sold and paid exactly like real ones (auto-sell, Fortune and sell
  multipliers all apply) but nothing is destroyed, so they never advance a mine's reset. Both then
  run your enchants a second time on the same break.
- **Double Strike** (GEMS) — the pure version: no extra blocks, just a chance to proc every enchant
  on the pickaxe a second time, Explosive / Nuke / Layer / Laser Beam and every finder included.
- **Super Token Miner** (GEMS) — multiplies the tokens **Token Finder** pays out, reaching **1001x**
  at level 100.
- **Doomfall** (GEMS) — rains TNT onto the mine, 8 strikes per proc each destroying a sphere where it
  lands, with the TNT visibly falling first. Strike count, radius, scatter and fall speed configurable
  behind hard caps.
- **Prism Break** (GEMS) — crystals shatter a radius of blocks and grant a bonus **Tokens + Gems**
  payout on top. First enchant to pay two currencies; the new `bonusRewards` block is reusable by
  custom enchants.
- **Prodigy** (GEMS) — money payout scaling with the player's **pickaxe level**, via the new
  `pickaxeLevel` / `maxPickaxeLevel` formula variables, so it adapts to whatever ladder a server runs.
- **All seven sit at the end of the Gem tab (slots 38-44)**, clear of every bundled enchant addon
  (Voucher, Robot, Pet and Bomb Finder). The menu relocates clashes automatically, but which one
  moves depends on load order - keeping them distinct makes the layout identical on every server.
- **Doomfall and Prism Break now advance mine resets.** Both shipped firing only X-Prison's own
  aggregate break event, which external mine plugins cannot see, so the blocks they destroyed never
  counted toward a mine's reset percentage. They now fire per-block events like every other area
  enchant.
- **Thrown and falling TNT are no longer server entities.** Doomfall and the Bombs module now send
  client-side TNT through PacketEvents or ProtocolLib when either is installed, falling back to
  particles when neither is. A packet library that cannot send what X-Prison needs is detected when
  it is selected rather than mid-flight, and anything that still fails degrades to particle TNT
  instead of interrupting the effect. Nothing spawns, ticks or is tracked; thrown bombs stay visible to
  everyone within 96 blocks. Enchant effects are also sent only to the player whose enchant fired,
  instead of being rendered for every player in range.
- **Re-procs never chain.** The three re-proc enchants are skipped inside the second pass, so one
  block break costs at most two enchant passes however many a player stacks.
- **Token Merchant and Gem Merchant now do what their menus always claimed.** Both are scoped to
  their named finder via the new `sourceEnchant` key instead of multiplying every token or gem
  received while mining. *This changes payouts on existing servers* — delete the `"sourceEnchant"`
  line from the enchant's `.json` to restore the old behaviour.
- **Currency multipliers are exact again.** The merchant enchants multiplied through `double`,
  which rounds above ~9 quadrillion; the multiplication is now `BigDecimal` end to end.
- All 7 enchants ship in both setup bundles.

---

## Events 1.0.3 — Armor Training 🛡️ (2026-09-13)

- **New bundled event: Armor Training** — 2× armor XP for XPrisonArmors 2.0+ for 30 minutes, with
  bossbar, titles and broadcasts, in the scheduler pool like every other event.
- **New effect type `PROGRESSION_XP_MULTIPLIER`** — scales the XP of any companion-plugin progression
  that fires X-Prison's `PlayerProgressionXpGainEvent` (`progressions: [xprisonarmors:armor]`
  targets one, empty targets all). Needs X-Prison 2026.3.8.7+; inactive on older cores.
- **Upgrades now receive new bundled events.** Each default event file is offered exactly once
  (`events/.offered-defaults`), so `armor-training.yml` appears after updating while events you
  deleted stay deleted.

---

## X-Prison 2026.3.8.7 — API 1.10 progression event, X-Armors in the store 🔌 (2026-09-13)

- **X-PrisonAPI 1.10 gains `PlayerProgressionXpGainEvent`**: a generic, cancellable XP-gain event
  with a namespaced progression key. XPrisonArmors 2.0 fires it for its armor progression and the
  Events addon's Armor Training scales it — neither plugin needs to know about the other. No core
  behaviour changes; this release ships the new API class.
- The Plugins tab of `/xprison store` now describes **X-Armors — Armor Progression** as what it is
  and links to its new resource page.

---

## X-Prison 2026.3.8.6 — Bombs fly where you aim, packet mines included 💣 (2026-09-13)

- **Bombs no longer fall through packet mines.** A thrown bomb used to be a real item with real
  physics; on a packet ("virtual") mine the server has no blocks under it, so it fell through the
  floor and detonated below the mine. The impact point is now decided the moment the player
  right-clicks: the block they clicked (virtual blocks count as solid), or — for an air click or a
  drop — up to `throw-distance` blocks ahead and down onto the surface.
- **The player still sees a TNT fly** from their hand to the impact point, sit there blinking for
  `explosion_delay` seconds (now counted from landing; `0` explodes on landing) and go off with the
  explosion burst and sound. The TNT is purely cosmetic: killing it, a chunk unload or a plugin
  cancelling its spawn changes nothing.
- New `bombs.yml` keys (mirrored into both setup bundles): `throw-distance: 5`,
  `animation.flight` (turn the flight off — the TNT then appears at the impact point) and
  `animation.max-concurrent-flights: 30` (a server-wide cap; bombs above it skip the flight and
  still explode). The flight costs one entity teleport per flying bomb per tick and all bombs share
  a single scheduler task.
- **Fixed:** cancelling `BombThrowEvent` destroyed the bomb; a refused throw (`not_in_mine`) still
  put the player on cooldown; two bombs landing together merged and one vanished; in-flight bombs
  were lost when the module was disabled (they are refunded now).
- For addon developers: `BombThrowEvent#getLocation()` is now the impact point, and
  `Bomb#getExplosionDelay()` is documented as seconds.

---

## Dashboard 1.6.3 — Permission defaults in the catalog 🖥️ (2026-09-12)

- `GET /api/diagnostics/permissions` now carries `"default"` on every node (`TRUE` / `OP` /
  `FALSE`), the value X-Prison 2026.3.8.5 registers it with. Absent on an older core. Built against
  X-PrisonAPI 1.10-SNAPSHOT, which adds `PermissionEntry#defaultValue()`.

---

## Dashboard 1.6.2 — The player index no longer depends on the Ranks module 🖥️ (2026-09-12)

- **Fixed** the startup warning `Player index backfill failed: ... getRanksApi() is null` on servers
  with Ranks disabled. The player index is now seeded from whichever of Ranks, Prestiges and
  Rebirths are enabled, combined; with all three off it says so once and moves on.

---

## X-Prison 2026.3.8.5 — The in-game store lists the new bundles 🛒 (2026-09-12)

- **The Bundles tab of `/xprison store` matches the Prison Store again** after this week's
  rebundling. It now lists the eight bundles on sale, with current prices and discounts:
  **OP Prison Setup | Launch** ($49.47, 34% off), **OP Prison Setup | Complete Season** ($113.00,
  50% off), **Enchant Pack** ($39.48), **Addon Pack** ($74.88), **Casual Prison Bundle** ($100.03),
  **OP Prison Bundle** ($156.89), **Developer Prison Bundle** ($218.92) and **Developer Max Prison
  Bundle** ($267.50).
- The retired Starter, Essential, Complete, Ultimate and Complete OP Prison Server bundles are gone
  from the menu. Nothing else in the store changed. The full list, with links, is on the
  [Home page](https://github.com/Drawethree/X-Prison/wiki#bundles--save-3450).

---

## X-Prison 2026.3.8.4 — Maxed enchants glow, and a way out of the skins menu ✨ (2026-09-09)

- **A finished enchant's icon now carries the enchanted glint.** No more reading `100 / 100` on
  thirty icons to work out what is left to buy — the done ones shine, the rest do not.
- **It is careful about prestige.** An enchant at max level with a prestige *ready to claim* does
  **not** glow, because there is still something to click. Max level with no prestige, or max level
  at max prestige, both glow.
- **On by default, with a switch per menu.** `enchant_menu.item.glow_when_maxed`,
  `disenchant_menu.item.glow_when_maxed` and `enchant_upgrade_menu.enchant_display.glow_when_maxed`
  all default to `true`. Set any of them to `false` to keep those icons plain.
- **The glint is cosmetic only.** No vanilla enchantment is added to anything a player can take out
  of the menu, and nothing about pricing, refunds or prestige changed.
- **Pickaxe Skins has a visible "Go Back" button**, at slot `27`. The menu already returned you to
  the Pickaxe Menu when you closed it; now there is a button that says so.
- **It only appears when there is somewhere to go.** Opened from the Pickaxe Menu it returns there;
  opened straight from `/skins` the slot stays empty — the same way the Pickaxe Quality menu's back
  button already behaves. Set `enabled: false` to remove it.

- **`/xprison lint` stopped crying wolf about enchant slots.** The pickaxe menu draws one grid per
  currency tab, so a Money enchant and a Gem enchant can share page 1 slot 19 and never meet. The
  check now compares slots inside a single currency's menu, and skips enchants set to
  `"enabled": false`, which are never drawn at all.
- **A clash it does report is a warning, not an error**, and it says what really happens: the second
  icon is pushed to the next free slot rather than hidden.
- **A disabled currency logs one line instead of two**, and that line tells you what it means for
  your server — anything priced in that currency will not work — instead of naming a Java exception.

See [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants),
[Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies) and
[Pickaxe Skins](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Skins) for the full reference.

---

## X-Prison 2026.3.8.3 — Rank prices that grow with prestige, and safer add-on shutdown 📈 (2026-09-09)

- **Rank costs can now scale with prestige and rebirth.** Until now a rank cost the same every time
  a player climbed the ladder, so someone on their fifth rebirth paid exactly what a brand-new
  player paid and each cycle through A–Z felt shorter than the last. The new `cost-scaling` block
  in `ranks.yml` multiplies every rank's `Cost` by a factor worked out from the player's current
  prestige and rebirth.
- **You write the curve.** The shipped example, `1 + (prestige * 0.02) + (rebirth * 0.5)`, adds 2%
  per prestige and 50% per rebirth. Write `1.05 ^ prestige` instead and it compounds; use `rebirth`
  alone and only rebirths move the price. Variables available are `prestige` and `rebirth`.
- **It ships switched off.** Nothing changes on your server until you set `enabled: true`, so
  updating cannot disturb a balanced economy.
- **Guard rails so a formula cannot break your ladder.** A rank can never cost *less* than the
  price in your config, `max-multiplier` caps how far the price can climb — which matters on an
  unlimited-prestige ladder, where a compounding formula would otherwise pass anything a player
  could pay — ranks priced at `0` stay free, and a typo in the formula falls back to normal pricing
  instead of breaking `/rankup`.
- **Prestige and rebirth prices are untouched.** Those already scale on their own through
  `increase_cost` in `prestiges.yml` and each rebirth's own requirements, so they are deliberately
  left out of this.
- **Players can see why the price went up.** The `/ranks` menu and the "not enough currency" message
  show the scaled price, and both accept `%base_cost%` and `%multiplier%` if you would rather show
  the original price beside what the player actually pays. Two new placeholders come with it:
  `%xprison_next_rank_base_cost%` and `%xprison_rank_cost_multiplier%`.
- **Add-ons no longer lose data when the server stops.** X-Prison closed its database connection
  *before* telling add-ons to shut down — and add-ons save their work at exactly that moment, so the
  save had nowhere to go. The visible cost was Player Vaults: **any vault a player had open when the
  server stopped lost whatever was in that window**, with a single console line as the only trace.
  Crystals was exposed the same way. Add-ons now shut down while the database is still open.
- **A misbehaving add-on can no longer break the ones after it.** When an add-on shut down, anything
  it was listening for stayed registered even though its code had been unloaded — producing a wall
  of errors that looked like they came from X-Prison, and double-reactions across a disable/enable
  cycle. X-Prison now releases an add-on's listeners itself.

See [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks) for the full cost scaling reference.

---

## X-Prison 2026.3.8.2 — The enchant menu remembers your page ↩️ (2026-09-08)

- **Closing a menu returns you to the page you left.** Page across the enchant menu to the enchants
  you are actually working on, open one, close it — and you land back on that page, on the same
  currency tab, with the same filter still applied. Previously every close dropped you on page one,
  which on a full enchant list meant clicking back across the menu after every single upgrade.
- **Every screen behind the enchant menu does it.** An enchant's upgrade menu, Disenchant, Pickaxe
  Slot, Pickaxe Settings, Enchant Notifications behind it, Pickaxe Skins and Pickaxe Quality all
  hand you back your page — whether you close them or use their back button.
- **Nothing to configure.** A setup whose enchants fit on one page behaves exactly as before, and
  `/disenchant`, which opens the disenchant menu with no enchant menu behind it, still starts on
  page one.

---

## X-Prison 2026.3.8.1 — The store, in game 🛒 (2026-09-08)

- **The whole Prison Store, browsable in game.** `/xprison store` — also `/xprison addons`,
  `/xprison shop`, `/xprison buy` — opens a catalogue of all 40 products we sell: plugins,
  dashboards, addons, enchants, the season setup and every bundle, each with its price and a
  one-line description. Tabs across the top filter by category, and the first tab lists the lot
  across three pages.
- **It knows what this server already has.** Anything installed is badged
  **PURCHASED · INSTALLED** and glows in the grid; an addon that is loaded but switched off reads
  **PURCHASED · DISABLED** instead. A *Your Collection* banner counts how many of the detectable
  products you hold against how many exist, so the menu answers "what am I missing?" without any
  cross-referencing. Detection covers both X-Prison addons and standalone plugins.
- **Ordered around what you have not bought yet.** Products you do not own sort to the front of
  every tab, and a toggle above the grid hides what you already own outright — so an owner with
  27 of 28 sees the one gap rather than 27 green ticks.
- **Bundles show what they save you.** Each bundle prints its price against the full price with the
  percentage saved. A *Custom Bundle* entry points at the Discord for anything the standard bundles
  do not cover.
- **One click to the resource page.** Clicking any product closes the menu and drops a clickable
  link straight into chat, so the BuiltByBit page is one click away in your browser.
- **Server owners only.** The menu sits behind `xprison.admin` like the rest of `/xprison`, so
  players never see it. It is also reachable from the main menu, behind the new
  `xprison.mainmenu.store` permission.

---

## X-Prison 2026.3.8.0 — Milestones, with a menu 🏅 (2026-09-07)

- **Milestones become a module with a menu.** `/milestones` opens a tab per track — prestige,
  blocks, playtime and rebirth — showing the player's live value, the level they have reached, a bar
  to the next one, and what each milestone asks for and pays. Switches off with
  `modules.milestones`.
- **A milestone now pays out once.** Milestones fire on crossing a threshold, and prestige resets on
  every rebirth, so a player used to collect the whole prestige set again on each of the ten
  rebirths. Each track now remembers the highest value ever reached and only pays above it.
- **The menu is yours to shape.** Both item names and both lore lists are templates in
  `milestones.yml` with placeholders, so any line can be reordered, recoloured, translated or
  deleted. Every icon takes a material, a base64 head texture and custom model data — tracks,
  claimed and locked items, page arrows and the close button. Command aliases, a permission per
  track, number and duration formats, and the progress bar are all configurable too.
- **Auto-prestige buys the whole jump at once.** It works out how many levels the balance covers and
  applies them in one step instead of one level at a time, so a ladder in the millions resolves
  instantly. `/prestige add` does the same. New `currency-per-prestige` option pays an amount per
  level as a single grant.
- **Currencies can be bound.** A `transferable: false` currency cannot be paid to another player or
  withdrawn into a note. Defaults to `true`, so nothing changes until you opt one out.
- **Menus are no longer italic.** Minecraft styles a custom item name italic unless the text says
  otherwise, which is the anvil-rename look rather than a designed menu. Every name and lore line in
  every X-Prison menu now renders upright, unless a line asks for italics itself with `<i>`.
- **The milestones menu ships looking finished.** A dark frame with blue accents, a textured head
  per track, and a `gui.decorations` block like the other menus have. The `rank` and `pickaxe-level`
  tabs come configured instead of falling back to a default icon and slot. An existing
  `milestones.yml` keeps its own values — replace the `gui:` block to take the new look.
- **Milestone tracks are an extension point.** Prestige, rebirth, rank, blocks, playtime and pickaxe
  level are no longer the only tracks there can be: a plugin registers a `MilestoneTrack` and server
  owners can write `type: <its key>` in `milestones.yml` straight away, with the same tab, bar and
  once-only payout. Entries naming a track that has not registered yet wait for it instead of being
  discarded, so load order does not matter.
- **Milestone values are `BigDecimal`.** A track can measure a currency at OP scale. Existing
  thresholds are unchanged and the stored high-water marks migrate themselves on first start.
- **Milestones have a developer API** — `api.getMilestonesApi()`, split into a registry of what
  exists and a view of where a player stands, plus a cancellable `PlayerMilestoneReachedEvent`
  before every payout. See [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API).
- **The `rank` track works properly.** Its milestones fired, but the menu showed no progress for it.
- **Upgrade note — number suffixes.** The ladder loses lowercase `q` and renames `SP` to `ST`,
  reading `k M B T Q QT S ST O N D`. **`Q` now means 10^15 rather than 10^18.** Re-check any config
  value written with a letter suffix above `T`. The bundled configs use none, so most servers are
  unaffected.

---

## Dashboard 1.6.0 — The panel, tidied 🎨 (2026-09-03)

Requires **X-Prison 2026.3.7.0 or newer**. A presentation and correctness pass over the whole panel.
No features were removed and nothing about accounts, permissions or settings changed.

- **Every toggle on Settings and Progression was missing.** 24 switches were drawn by a component
  the panel could not build, so the row never appeared. The settings were fine; there was no way to
  reach them from the panel.
- **Every MiniMessage field previews what it will look like** — around sixty of them, with lists
  previewing as the stack of lines they become. Fields holding console commands are left alone.
- **Give Bomb is a tab on the Bombs page** rather than a second sidebar entry; the old address
  redirects.
- **Demo mode fills in both credentials**, not just the username.
- **Number settings were being submitted as text** in 44 fields — logging sizes and intervals,
  retention days, HUD ticks, bomb radius and delay, multiplier values, auto-rankup intervals. Fields
  meant to be narrow were also ignoring their width.
- **An expired session left your username, role and permissions in the browser** after clearing the
  token. The session is dropped whole now, and the login page says it expired.
- **The audit log's "All actions" filter could not be selected.**
- **The browser tab icon never loaded** — the request fell through to the app shell.
- Pages that fail to load say so and offer a retry instead of a placeholder that never resolves.
- Pages name themselves in the tab; a mistyped address gets a real not-found page; opening a page
  your account cannot see explains why rather than bouncing you.
- A page that fails to render no longer blanks the panel.
- Light mode was fixed in the many places where status colours were dark-mode shades. Warnings and
  rank badges no longer share one yellow.
- One set of components draws every control now, so spacing, focus rings and disabled states match.
  The gang detail panel is a real drawer with focus handling and Escape.
- Pages load faster after the first: only the sign-in and dashboard screens download up front.

---

## Dashboard 1.5.1 — Security hardening 🔒 (2026-09-02)

A recommended update for anyone running the panel on a reachable address. A loud warning on
insecure setups, demo mode off by default, reward commands restricted to admins, immediate sign-out
on account changes, stronger login throttling, two-factor that cannot be turned off with a password
alone, and a contained log viewer. See the addon's own changelog for the full list.

---

## Dashboard 1.5.0 — Catching up with eight core releases 🖥️ (2026-09-02)

Requires **X-Prison 2026.3.7.0 or newer**.

The panel had not moved since core `2026.3.1.9`. X-Prison shipped eight releases in the meantime, and
one feature here had stopped working outright rather than merely falling behind.

> **After updating, grant the new staff permissions to any account that should have them.** New
> permissions are never added to existing accounts automatically — a staff account that had everything
> before will not see the new pages until you tick them in **Staff Manager**. ADMIN accounts are
> unaffected.

### Fixed: the log viewer only showed one file

`2026.3.6.2` reorganised `plugins/X-Prison/logs/` into `latest.log` plus `archive/`, `errors/`,
`debug/` and `dumps/`. The panel only ever looked in the top level, so from that release onward it
listed exactly one file. `errors.log` — the one you actually want when something has gone wrong — was
unreachable, and so was every rolled archive.

The viewer now understands the folder layout and labels each file with the folder it came from. It
still tails and downloads gzipped rolls, and path traversal is refused exactly as strictly as before.

### Fixed: broadcasts printed their own colour codes

X-Prison has been MiniMessage-native for a while, but the panel was still sending broadcasts, admin
messages and pickaxe display names as legacy `&` codes — so typing a gradient produced literal
`<gradient:#f7b733:#fc4a1a>` text in chat.

All three now go through the plugin's own text pipeline, so anything that works in a config file works
here. The broadcast box previews it live, gradients and hex included, and still accepts `&` codes.

### Fixed: the Pickaxe Creator could build a pickaxe the plugin ignores

Since `2026.3.5.0`, `/createpickaxe` refuses any material not in `supported-pickaxes`, because
enchants, levels, quality, skins, auto-sell and mining stats all key off that one list. The panel had
no such check, so it would happily hand a player a fully enchanted golden pickaxe that silently did
nothing. It now offers only supported materials and refuses anything else, naming what is allowed.

### New: Config Health

A new page showing what X-Prison's own configuration checks find — the same results as `/xprison lint`
without needing to be in-game: enchants fighting over a GUI slot, enchants priced in a currency that
does not exist, an empty `supported-pickaxes`, and mines whose percentages do not total 100 % or that
have no teleport point. Findings are grouped by file with the genuinely broken ones first.

The page also lists the warnings X-Prison collected while starting up — which otherwise scroll off the
console and are gone — and the enabled state of every module.

### New: Progression

The rank, prestige and rebirth ladders were never editable from the panel at all. They are now, one
tab each: costs, prefixes and the commands each rung runs, with a live preview of the prefix. Rebirth
requirements are edited as a proper list, each one switchable on and off without deleting it.

The same page holds the automation from `2026.3.6.2` — Auto Rankup, Auto Prestige and Auto Rebirth,
their check intervals, what each is called in `/toggles`, and the default a player follows before ever
opening that menu — plus the prestige and rebirth confirmation screens.

### New: Milestones

[`milestones.yml`](https://github.com/Drawethree/X-Prison/wiki/milestones.yml) arrived in `2026.3.6.0`
and nothing surfaced it. There is now a full editor: title, subtitle, chat message, broadcast, sound,
firework and commands, per milestone.

All six trigger types are supported, including **blocks mined** and **playtime** from `2026.3.6.2`.
Those two climb in jumps rather than one step at a time, so the plugin fires them once when the
threshold is crossed — the editor says so and hides the "exact only" switch, rather than letting you
set something the server will quietly ignore.

### New: Bombs

Bombs had only ever had a *give* button. You can now edit the bomb types themselves — radius, fuse,
sounds, and the item each appears as with its lore and custom model data — plus the throw cooldown,
what triggers a bomb, the command aliases and every message the module sends.

The page carries a standing reminder that since `2026.3.6.1` a bomb only works inside a WorldGuard
region flagged `mine-bombs: ALLOW`, and that regions created before that release need the flag adding
by hand.

### New: per-player automation toggles, and an in-game permission reference

A player's own Auto Rankup / Auto Prestige / Auto Rebirth choices now appear on their profile and can
be changed **whether or not they are online**. Each shows the permission that gates it, and a switch
that is off server-wide says so plainly instead of looking broken.

**Staff Manager** now lists every permission node X-Prison checks, grouped by area, each with a
plain-English description — generated from the plugin itself, so it is always complete for the version
you are running.

### New: auto-smelt and currency leaderboard editors

- **Sell Prices** gains an **Auto Smelt** tab. Since `2026.3.2.5` the smelt map applies to every drop
  a miner collects, including blocks broken by area enchants and bombs, so it is worth having
  somewhere to set it. It never affects AutoSell earnings, and the tab says so.
- **Currencies** gains the `/<currency> top` leaderboard settings from `2026.3.6.0`: page size, how far
  back players can page, the cache window and the full message format.

### New: Settings tabs for everything `config.yml` grew

- **Player Experience** — progress-bar colours with a live preview, the welcome-back summary and its
  three lines, the `/toggles` menu layout, and the feedback sounds including the page-turn click.
- **Menus & NPCs** — the *open a menu for another player* switch that makes NPC menus work, and its
  four messages.

### MiniMessage is rendered everywhere it is displayed

Rank, prestige and rebirth prefixes used to print their own tags — a prefix set to a gradient showed
up in the panel as `<gradient:#FFD700:#FF8C00><bold>P9,506</bold></gradient>` rather than as coloured
text. Anything the plugin owns and the panel merely displays now renders the way the server will
render it in-game: progression prefixes, currency names and their prefix/suffix chips, gang member
ranks, auto-miner tier names and the live mining currencies.

**Editable fields are deliberately left raw.** A config editor has to show you the tags so you can
change them, so every input still holds the real text and previews the result beside it. Only
displays are rendered.

### The sidebar collapses

Every sidebar group can be collapsed by clicking its heading. The choice is remembered per browser,
so the sidebar keeps the shape you left it in.

### Long lists are paginated

Battle Pass tiers, Pickaxe Levels, Sell Prices, the progression ladders, Quests, Milestones and
Block Rewards now page 25 rows at a time instead of rendering the whole list. A 100-tier battle pass
or a four-figure pickaxe level curve no longer builds a table thousands of rows long on every visit.

### Also in this release

- A **Live Activity** feed on the home page. The backend had been broadcasting rank-ups, prestiges,
  rebirths, pickaxe level-ups, quality upgrades, battle-pass tiers, quest completions and gang changes
  all along, and nothing was listening. They now appear as they happen, filtered by what your account
  is allowed to see.
- **Live Mining** was reachable only by typing its URL — it is in the sidebar now.
- Deleting a rank, bomb or milestone from the panel leaves its section heading in place, which is what
  X-Prison's config updater needs in order to honour the deletion. Without it, the entry came back on
  the next restart.

See [Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard) for the full page reference.

---

## X-Prison 2026.3.7.3 — Readable console lines for coloured enchant names 🖥️ (2026-09-07)

Startup no longer dumps a wall of colour codes into the console when enchant packs register.

- Reported by a customer running the Animated Enchants packs: every enchant registered at startup
  printed something like `§aRegistered enchant §x§f§f§8§0§0§0M§x§f§f§8§7§0§0e…` instead of the
  enchant's name. Gradient names carry one hex colour per letter, in a *chat* encoding that many
  consoles, log files and hosting panels print raw.
- **Register / unregister lines now log the plain name** — `Registered enchant Meteor Strike created
  by Drawethree` — so the line reads correctly everywhere, `latest.log` and panel consoles included.
- **Any remaining hex colour in a console line is written as the closest standard colour code**, so
  no module or add-on can reintroduce the noise.
- Nothing in-game changes: item names, menus, chat and holograms keep their full gradients. Only what
  the console prints is affected.

---

## X-Prison 2026.3.7.2 — A real mute button for enchant chat, and currency numbers that obey your format 🔇 (2026-09-05)

Two customer-reported fixes. Drop the jar in and restart.

### "Enchant Proc Messages" now silences every enchant

Turning **All Enchants Proc Message** off in Pickaxe Settings did not stop Explosive, Laser, Charity
and friends from messaging on every proc. The only cure was walking the Enchant Notifications list
and switching each one off by hand.

That was never a master switch. It only controlled one extra generic line — `Your %enchant% enchant
procced!` — layered on top of whatever each enchant already said. Its own lore claimed "No message is
shown when your enchantments proc", which was simply wrong.

It now does what the name promises:

- **Enchant Proc Messages: ON** (the new default) — an enchant messages you when it procs, as long as
  its own entry in **Enchant Notifications** is enabled too.
- **Enchant Proc Messages: OFF** — *nothing* messages you, whatever the Enchant Notifications list
  says. Your enchants keep procing and keep paying out; only the chat lines stop.

One click to mute mining chat, one click to bring it back, and the per-enchant list is still there
for players who only want a few enchants to speak up. Add-on enchants are covered automatically —
every AoE add-on resolves its proc message through the same API check, so nothing needs updating.

**What changed in `enchants.yml`:**

| Before | After |
|---|---|
| `pickaxe_settings.all_proc_toggle` | `pickaxe_settings.proc_messages_toggle` |
| `pickaxe_settings.default-states.all-proc-message: false` | `pickaxe_settings.default-states.proc-messages: true` |
| `messages.all_proc_message` | removed — the generic line is gone |

The new keys are merged into your config on startup. The old `all_proc_toggle` section and the
`all_proc_message` line are simply ignored from now on; delete them whenever you like. If you had
restyled that toggle item, restyle `proc_messages_toggle` to match.

Nobody goes silent on update: the new setting starts **on** for every pickaxe, including pickaxes
whose owners had switched the old toggle off.

### Currency short-format now respects your `format:` pattern

A currency configured with `format: '#.#'` still rendered `5.503T` instead of `5.5T`, and
`format: '#'` turned 1005 credits into `1.005k`. The short-format path was ignoring the pattern
entirely and hard-coding three decimal places on the abbreviated number.

The abbreviated number now goes through the same `format:` pattern as the full number, so the decimal
places you asked for are the decimal places you get:

| `format:` | 5,503,000,000,000 | 1,005 |
|---|---|---|
| `#` | `6T` | `1k` |
| `#.#` | `5.5T` | `1k` |
| `#.##` | `5.5T` | `1k` |
| `#,##0.###` | `5.503T` | `1.005k` |

Two related fixes came with it:

- **`trim-zeros: true` finally works with `short-format: true`.** It only ever trimmed zeros at the
  very end of the string, so a tier letter blocked it and `5.00k` stayed `5.00k`. It now trims the
  decimals and keeps the suffix — `5.00k` becomes `5k`, `5.50k` becomes `5.5k`.
- **No more `1000k`.** When rounding pushed the number up to a full thousand (999,600 with
  `format: '#'`), you used to get `1000k`; it now carries to the next tier and shows `1M`.

Nothing to configure — your existing `format:` values simply start being honoured. If you preferred
the old look, set `format: '#,##0.###'` and `trim-zeros: false` on that currency.

---

## X-Prison 2026.3.7.1 — Pickaxes work outside the mines, and X-Prison can be switched off per world 🌍 (2026-09-05)

Two fixes for multi-world servers, and for anyone whose players could not break blocks away from the
mines. Drop the jar in and restart — the new key ships empty, so nothing changes until you fill it in.

### Vanilla pickaxes are no longer blocked

X-Prison treated **every** diamond and netherite pickaxe as a prison pickaxe, and stopped the block
break whenever it happened outside a WorldGuard region flagged `upc-enchants allow`. A brand-new
vanilla pickaxe was caught by that too, so survival, plot and build areas became unmineable and the
only cure was disabling the plugin.

Now only a real X-Prison pickaxe — one that has been enchanted, or that carries its identity tag — is
held back outside a flagged region. A plain pickaxe always breaks blocks, everywhere. Nothing changes
inside your mines.

If you tried to work around this with `/rg flag __global__ upc-enchants allow`, that was never going
to work: WorldGuard does not include `__global__` when it looks up the regions at a location, so the
flag was invisible to the plugin. Only a region made with `/rg define` was ever seen.

Related, and previously hidden behind the above: **AutoSell** no longer cancels a break just because
the block could not be turned into an item, and no longer collects blocks or replaces vanilla drops
in worlds it has no business in.

### New: `disabled-worlds` in `config.yml`

List the worlds X-Prison should stay out of entirely:

```yaml
disabled-worlds:
  - survival
  - plots
```

In those worlds the plugin behaves as if it were not installed — vanilla pickaxes break and drop
normally, no enchant triggers, no blocks are credited, nothing is auto-sold, no pickaxe XP, no mining
stats, no quest / battle pass / milestone progress, and bombs stay inert. World names are
case-insensitive.

This is **empty by default**, so updating changes nothing until you fill it in.

Do not confuse it with `disabled-worlds` in `enchants.yml`, which is narrower and unchanged: that one
only switches enchants off while the rest of the plugin keeps counting blocks and paying out. Use the
`config.yml` one for a survival or plot world; use the `enchants.yml` one when you still want mining
to count but without enchants.

> **Addons are not covered yet.** Installed addons can still react to mining in a world on this list.
> That is coming in a follow-up.

### Lucky Blocks in the core are now deprecated

The `lucky-blocks` section of `blocks.yml` is deprecated and will be removed in a future release. The
[Lucky Blocks addon](https://github.com/Drawethree/X-Prison/wiki/Lucky-Blocks) replaces it.

Nothing breaks today. If you have lucky blocks configured they keep working exactly as before; the
console prints one reminder on boot naming how many block types are still set up.

- `blocks.yml` ships with `lucky-blocks: {}` on a **new** install. Existing configuration files are
  untouched — the section is now treated as your data rather than ours, so an update never adds a
  lucky block back or takes one away.
- For addon developers: `XPrisonBlocksAPI#hasItemSuppressingLuckyBlocks()` and
  `#isBlockItemSuppressed(Block)` are marked `@Deprecated`. They keep working for as long as the
  feature does.

**Read this before you plan a migration.** The addon is a *different mechanic*, not a rename. It drops
a collectible item of a rolled rarity while a player mines, and that item opens after a further number
of blocks are mined. It cannot make one block type pay out when broken, and it has no equivalent of
`give-block: false` (the block being consumed instead of dropping or auto-selling). If your server
depends on either of those, stay on `lucky-blocks` for now — the removal will not happen without a
replacement being available first.

The two shipped setup bundles still use lucky blocks and are unchanged.

---

## X-Prison 2026.3.7.0 — The self-checks are readable from outside the game 🔌 (2026-09-02)

An API release. Nothing changes for players, and no configuration is touched — this exists so the
[Dashboard](https://github.com/Drawethree/X-Prison/wiki/Dashboard) addon (and any addon you write) can
read what X-Prison already knows about itself.

### Three self-checks, no longer trapped in chat

`/xprison lint`, `/xprison health` and `/xprison perms` each computed something useful and then printed
it to chat, where nothing else could get at it. All three are now available to addons:

- **The configuration linter** — enchants fighting over the same GUI slot, enchants priced in a
  currency that does not exist, an empty `supported-pickaxes`, mines whose percentages do not total
  100 % or that have no teleport point.
- **The startup warning digest** — the warnings collected while the plugin enabled, kept so they can be
  read long after the console has scrolled past them.
- **The permission catalog** — every node X-Prison checks with a plain-English description, generated
  from the plugin's own constants, so a node cannot be added without documenting itself.

The Dashboard uses this for its new **Config Health** page, which shows the same findings
`/xprison lint` does without anyone having to be in-game to run it.

### Auto Rankup, Auto Prestige and Auto Rebirth can be changed for offline players

The three per-player toggles introduced in `2026.3.6.2` were stored against the player object, so they
could only be read or changed while that player was online. They now work by UUID as well, reading
straight from `XPrison_PlayerPreferences` when the player is away.

The in-game path is unchanged and no slower: the auto-rankup check still reads from memory on every
tick it runs, exactly as before.

### For addon developers

Two additions to `X-PrisonAPI`, both optional:

```java
XPrisonAPI.getInstance().getDiagnosticsApi();        // lint findings, startup warnings, permissions
XPrisonAPI.getInstance().getPlayerPreferencesApi();  // auto-rankup / auto-prestige / auto-rebirth
```

Both are `default` methods that throw `UnsupportedOperationException` on an older core, so an addon
compiled against this version still loads on an older one — guard the call if you support both.
`lintConfiguration()` must be called from the main thread; the preferences API documents which of its
reads can touch the database.

Any module or addon can store its own on/off switch in the same preferences table, and it appears in
`/toggles` automatically.

### Pickaxe levels can be set through the API again

`XPrisonPickaxeLevelsAPI.setPickaxeLevel(player, item, level)` returns `void`, which reads as
"this edits the item you passed in". It does not: levelling **rebuilds** the pickaxe — it writes the
level into the item's NBT, regenerates the display name and re-applies the enchant lore — and hands
back a *new* `ItemStack`. The API threw that result away, so the level was applied to a stack that
was immediately discarded.

The effect was that **every** API caller silently failed. In-game commands were unaffected, because
they use the manager directly and keep the returned item; only addons and the Dashboard hit it.
This is the same shape as the Pickaxe Skins bug fixed in 2026.3.1.9, in a second place.

Two things changed:

- **`setPickaxeLevel` now stores the rebuilt item back** into the inventory slot it found the
  original in, so existing addons start working without being recompiled.
- **A new `withPickaxeLevel` returns the rebuilt item**, for callers holding a pickaxe that is not
  in an inventory yet — the case the write-back above cannot help with, because there is no slot to
  write to.

```java
// Preparing a pickaxe before giving it out:
ItemStack pickaxe = new ItemStack(Material.DIAMOND_PICKAXE);
pickaxe = api.getPickaxeLevelsApi().withPickaxeLevel(player, pickaxe, 25);
player.getInventory().addItem(pickaxe);
```

`withPickaxeLevel` is a `default` method that throws `UnsupportedOperationException` on an older
core, so an addon compiled against this version still loads on an older one. **No existing signature
changed, so no addon needs recompiling.** See
[Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API).

> If you build pickaxes from an addon or the Dashboard's Pickaxe Creator, this is the release that
> makes the level actually stick.

**No existing signature changed, so no addon needs recompiling.** See
[Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API).

---

## X-Prison 2026.3.6.2 — A readable logs folder, calmer area enchants, per-player automation ⚙️ (2026-09-01)

Three changes worth a release. None of them need a config edit: drop the jar in and restart, and
every new key ships with the behaviour you already have.

### The logs folder is a folder you can read again

`plugins/X-Prison/logs/` used to be a flat pile — `latest.log` buried among every rolled archive of
every kind, with `errors-`, `debug-` and date-stamped `.gz` files all side by side. It is now one
file and four folders:

```
logs/
├── latest.log            the session running right now
├── archive/              rolled copies of latest.log
├── errors/               errors.log plus its own rolled copies
├── debug/                debug.log plus its own rolled copies
└── dumps/                support bundles from /xprison logs dump
```

Rolled files no longer carry a prefix, because the folder already says which log they came from —
`errors/2026-09-01-1.log.gz` is the first error file rolled on the 1st.

**Nothing to do on your side.** The first time X-Prison starts after the update it sorts any loose
files already in `logs/` into the new folders and tells you how many it moved. No log is deleted.

Retention (`max-age-days`, `max-total-size-mb`) now sweeps the subfolders as well, so the size cap
still covers the whole `logs/` folder, and the three files being written right now are never
deleted. `/xprison logs dump` writes its bundle into `logs/dumps/` and keeps the folder structure
inside the zip. See [Logging](https://github.com/Drawethree/X-Prison/wiki/Logging).

### Huge area enchants no longer land in a single tick

A Nuke or Layer configured to clear a whole mine used to destroy every one of those blocks — plus
the mine's reset accounting and the block-break event that quests and the battle pass listen to —
inside one server tick. One player doing that is survivable; a full mine of players doing it is
measurable lag.

Above 1,500 blocks a proc is now spread over consecutive ticks, 1,500 blocks at a time. Procs at or
below that size are completely unchanged, which is every stock enchant at its default cap.

- **The money, the drops, the proc message and the pickaxe XP arrive instantly, exactly as before,
  and exactly once.** They are settled the moment the enchant fires, before any block is cleared, so
  nothing about the reward is spread out or can be lost part-way. Only the blocks themselves
  disappear over the following ticks.
- Two players procing the same enchant at the same time can never mix up their blocks or their
  payouts, and logging out, dying or changing world part-way through cannot duplicate a payout or
  strand one.
- If the mine resets underneath a proc that is still running, the rest of the proc is cancelled
  instead of eating into the mine that just refilled.

### Auto Rankup, Auto Prestige and Auto Rebirth are now the player's choice

All three used to be all-or-nothing server switches — turning `auto-prestige` on prestiged
*everyone*, and a player who wanted to feel each rankup had no way out. The server switch now
decides whether the feature **exists**; each player decides whether it **applies to them**, from
`/toggles`. The choice is stored in the database, so it survives relogs and restarts.

- Nothing changes for an existing server: players who have never touched a toggle follow the new
  `auto-rank-up-default` / `auto-prestige-default` / `auto-rebirth-default` keys, which ship as
  `true`.
- A toggle only shows while its server switch is on, and can be hidden from a group by denying
  `xprison.ranks.autorankup`, `xprison.prestiges.autoprestige` or `xprison.rebirth.autorebirth` —
  they are allowed unless explicitly denied, so they can be sold as a donor perk.
- Rename the entries with `auto-rank-up-toggle-name`, `auto-prestige-toggle-name` and
  `auto-rebirth-toggle-name`.
- New `XPrison_PlayerPreferences` table, created automatically on H2, SQLite and MySQL.

### Also in this release

- **Automatic rebirth.** `auto-rebirth: true` in
  [`rebirths.yml`](https://github.com/Drawethree/X-Prison/wiki/rebirths.yml) rebirths players as soon
  as they meet every requirement, checked every `auto-rebirth-interval` seconds (default `5`). Off by
  default, and it skips the confirmation screen — it mirrors how `auto-prestige` already works.
  *Suggested by Ghourxy.*
- **A rebirth hint at max prestige.** Reaching the highest prestige now tells the player they can
  `/rebirth` to keep going, instead of leaving them at a silent ceiling. Text lives in
  [`prestiges.yml`](https://github.com/Drawethree/X-Prison/wiki/prestiges.yml) under
  `messages.max_prestige_rebirth`; set it to `''` to turn it off.
- **`%xprison_prestige_id_formatted%`** and **`%xprison_rebirth_id_formatted%`** — the prestige or
  rebirth number in short form, using the `number-format.suffixes` from `config.yml`. Prestige
  `1,000,000` renders as `1.0M`, so a scoreboard or nametag stays readable at high prestige. The
  plain `_id` placeholders are unchanged, and offline variants are included. See
  [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders).
- **`/xprison broadcast <message>`** (alias `/xprison bc`) sends a message to every online player
  and to the console, as raw MiniMessage — so a colour, a gradient or a hover works exactly as it
  does anywhere else in the config. Useful for a quick announcement without a second plugin. See
  [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions).
- **Two new milestone types: `blocks` and `playtime`.** Milestones could only fire on a rank,
  prestige, rebirth or pickaxe level. They now also fire on total blocks broken and on minutes
  played. Both are counters that climb in jumps rather than one step at a time, so they fire once
  when the threshold is crossed and ignore `exact`. See
  [`milestones.yml`](https://github.com/Drawethree/X-Prison/wiki/milestones.yml).
- **A silent flag for `/xprison <currency> give`.** Adding `-s` gives the currency without telling
  the receiving player — what you want when a reward command already announces itself, instead of
  the player getting two messages. Works for a single player and for a bulk give, and is offered in
  tab completion.

### Fixed

- **"Hide Maxed Enchants" now hides prestige enchants too.** A prestige-capable enchant sitting at
  its max level was labelled `Maxed Enchant` in the menu but never hidden, because hiding only
  counted an enchant as finished once its **prestige** was maxed as well. That is most of the
  prestige-capable enchants — Explosive, Nuke, Layer, Laser Beam and the finders among them — so the
  toggle looked broken. An enchant is now hidden whenever there is nothing to do with it right
  now, and comes back the moment its next prestige is **ready to claim**. The *Not maxed* filter
  follows the same rule.
- **The *Affordable* filter** no longer offers a level that cannot be bought on an enchant already at
  its ceiling.

---

## X-Prison 2026.3.6.1 — Readable symbols, clean lore, six fixes 🔧 (2026-08-31)

A fix release for the two things players see first and four things owners hit when their setup is
not the default one. No new options, no config changes — drop the jar in and restart.

### Pickaxe lore no longer shows a stray `</white>`

The pickaxe level progress bar was built as already-coloured text and then dropped into a lore line
that still had colour tags of its own. The bar cancelled them, and the leftover closing tag was
printed on the item:

```
Level: 2 [|||||||</white>]
```

The bar now carries its colours in the same form as the rest of the line, so the lore renders
exactly as written. The same fix applies to the progress bar in the unlimited-prestige menu.
`%xprison_pickaxe_progressbar%` is unchanged, so holograms and scoreboards keep working as they are.

### The Tokens and Gems symbols render again

Both currencies shipped with a prefix character that has no glyph in the standard Minecraft font, so
every balance showed a white box instead of a symbol — in chat, in the mining summary, and anywhere
else a currency prefix appears. Both defaults are now symbols the font actually has:

```yaml
tokens:
  prefix: "✪"
gems:
  prefix: "✧"
```

If you already set your own `prefix` in `currencies.yml`, your value is kept — nothing is
overwritten. See [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies).

### Rebirths work on servers without ranks

Two fixes for [Rebirths](https://github.com/Drawethree/X-Prison/wiki/Rebirths), both of which bite
setups built around private mines rather than public rank mines:

- **The module loads with `modules.ranks: false`.** A rebirth's rank requirement was checked against
  the Ranks module whether or not it was running, so the whole Rebirths module died with an internal
  error at startup. Rank requirements are now skipped when Ranks is off, and a rebirth that still
  enables one is reported as a config problem for that single rebirth instead of taking the module
  down.
- **`enabled: false` now really means off.** A disabled requirement was still *applied* when a player
  rebirthed — a switched-off currency cost was deducted, and a switched-off rank or prestige
  requirement still reset the player — even though it was correctly ignored when checking whether
  they were eligible. Disabled requirements are now ignored in both places, so you can keep one in
  the file as a template that costs nothing.

### Rank multipliers pick the strongest rank

When a player matched more than one entry under `rank-multipliers`, the entry listed **last** in the
file won. A player who kept an old rank's permission after being promoted, or an owner who listed
ranks strongest-first, quietly earned the weaker multiplier. X-Prison now compares what each matching
rank grants and applies the highest, whatever order the file is in. See
[Multipliers](https://github.com/Drawethree/X-Prison/wiki/Multipliers).

### `/xprison player` reads properly and finds the pickaxe

The Rebirth line printed the raw internal record, spilling that rebirth's entire requirement and
reward list into chat instead of its prefix. The Pickaxe section only inspected the item in hand, so
it was blank for any player whose pickaxe was elsewhere in their inventory — it now falls back to the
first supported pickaxe it finds and says which one it used, and explains itself when the module is
off or there is no pickaxe at all. Rank and Rebirth are read by UUID as well, so the whole card is
accurate for offline players.

---

## X-Prison 2026.3.6.0 — Sixteen quality-of-life changes 🛠️ (2026-08-29)

A quality-of-life release, drawn from an audit of the source rather than a wishlist. Nothing here
changes your economy, and every new option ships switched on with sensible defaults. Existing
configs keep working untouched.

### Leaderboards for every currency

`/tokens top`, `/gems top`, `/money top` — and the same for any currency you have added yourself.
Pages back to a configurable depth, and results are cached so a busy server never hammers the
database.

The same data reaches holograms and scoreboards through new placeholders:

```
%xprison_currency_tokens_top_1_name%
%xprison_currency_tokens_top_1_amount%
```

These read a snapshot refreshed in the background, so a hologram can ask for them every tick
without touching the database. Everything is configured under `leaderboard:` in `currencies.yml`,
including the layout itself. See [Currencies](https://github.com/Drawethree/X-Prison/wiki/Currencies).

### Config problems are easier to find

**Startup warnings are collected instead of scattered.** A config problem used to be one WARNING
line lost in a startup log thousands of lines long. X-Prison now ends startup with a short digest
naming how many there were and the first few, and `/xprison health` lists them all.

**`/xprison lint` checks your setup before your players do.** It reports enchants fighting over the
same menu slot, enchants priced in a currency that does not exist, an empty `supported-pickaxes`,
and mines whose block percentages do not total 100% or that have no teleport point. The slot check
is the valuable one — that kind of clash is invisible until a player opens the menu.

### New admin commands

- **`/xprison player <name>`** — balances, prestige, gang, blocks mined and quality tier on one
  screen. Works on offline players.
- **`/xprison perms [player]`** — every permission node grouped by module, each with a description
  of what it actually gates. Add a player name and each node is ticked or crossed for them.
- **`/xprison sim ranks|prestige <income per hour>`** — estimates the hours to each milestone and
  flags any step costing more than ten times the one before it, so you can see a wall before your
  players walk into it.

### Mines can be inspected and copied

**`/mines info <name>`** shows composition, volume, blocks remaining, reset timer and who is inside,
and warns when the percentages do not add up to 100%.

**`/mines clone <source> <new>`** copies a mine's blocks and settings into your current selection.
Building a progression of twenty mines was twenty rounds of clicking percentages; now it is twenty
commands.

### Paying everybody at once

`/<currency> give` accepts `@online` and `@all`. `@all` runs as one batched job and asks for a typed
confirmation first, because it cannot be undone:

```
/tokens give @all 1000000
> This gives 1,000,000 Tokens to 412 known player(s) and cannot be undone.
> Run /tokens give @all 1000000 confirm to confirm.
```

The command in that prompt is click-to-run and `confirm` tab-completes, so there is nothing to
retype.

`/setrank` and `/prestigeadmin set` now also work on players who are offline. The console tells you
when rank-up commands and effects were skipped because nobody was there to receive them.

### Filter the enchant menu

A new button cycles the pickaxe menu through **All**, **Affordable**, **Not maxed** and **Owned**,
remembered per player. On a server with a lot of addon enchants this is the difference between
finding an enchant and hunting for it. It stacks with Hide Maxed Enchants, and can be renamed,
moved or switched off under `enchant_menu.filter`.

### One settings menu

`/toggles` (or `/settings`) collects every personal on/off switch a player has into one place, so
they no longer need to remember a different command for each. Modules and addons register their own
switches, so anything you install appears there automatically.

### Rebirth and first prestige ask first

Rebirth resets rank and prestige and cannot be undone, so it now shows what you have and what you
get before it happens. The **first** prestige asks too — after that it stays out of the way. Both
are configurable and both can be switched off. Requirements and costs are still checked before the
prompt appears, and nothing is charged until the player clicks yes.

### A reroll button in the quests menu

Rerolling has worked as `/quests reroll` for a while, but nothing in the menu ever mentioned it.
There is now a button showing the cost and the cooldown live, and reporting when you cannot afford
it — so a player never clicks it only to be told no. It shares its cooldown with the command.

### Milestones

First prestige, first rebirth, pickaxe level 100 and 1000 now get a title, a sound, a firework and a
server broadcast. It is all driven by the new **`milestones.yml`**, where you can change the
thresholds and wording, run your own commands, and add as many of your own moments as you like —
watching ranks, prestiges, rebirths or pickaxe levels.

See [Milestones](https://github.com/Drawethree/X-Prison/wiki/Milestones).

### A welcome back summary

A few seconds after joining, players get a short list of what is actually waiting for them — an
unclaimed daily reward, finished quests, AutoMiner time left. When nothing is waiting, nothing is
sent. Configured under `welcome-back:` in `config.yml`.

### Smaller things

- **AutoMiner shows what an upgrade buys.** `Blocks / cycle: 40 (+15)` replaces having to remember
  what you had, via new `%..._delta%` placeholders.
- **Progress bars are yours to colour.** The bar used by ranks, prestige, pickaxe levels, the battle
  pass and the placeholders was hardcoded green and red. Both colours are now config options under
  `progress-bar:` in `config.yml`, in the same MiniMessage you use everywhere else. The unfilled
  half now defaults to grey rather than red, which no longer reads as an error.
- `/xprison health-check` picks up `health` as an alias.

---

## X-Prison 2026.3.5.0 — Netherite pickaxes work out of the box ⛏️ (2026-08-29)

### Both pickaxe types supported by default

`supported-pickaxes` in `config.yml` decides which materials X-Prison treats as prison pickaxes.
Enchants, Pickaxe Levels, Pickaxe Quality, Pickaxe Skins, AutoSell, AutoMiner and Mining Stats all
key off that one list — mine with anything not on it and every one of those features skips the block.

The list has always been yours to edit, but the shipped default only had `DIAMOND_PICKAXE`, so a
Netherite pickaxe did nothing on a fresh server until you found the setting. Fresh installs now ship
with both:

```yaml
# Pickaxe types X-Prison treats as prison pickaxes. Enchants, Pickaxe Levels,
# Pickaxe Quality, Pickaxe Skins, AutoSell, AutoMiner and Mining Stats only
# work on the materials listed here. Add or remove any pickaxe you like.
supported-pickaxes:
  - DIAMOND_PICKAXE
  - NETHERITE_PICKAXE
```

**Existing servers are left alone.** If you already have a `supported-pickaxes` list, the update does
not touch it — add `NETHERITE_PICKAXE` yourself if you want it. Nothing about your setup changes
underneath you.

Any pickaxe material works here, not just these two. Gold, iron, stone, wood — put it on the list and
every feature above follows it.

### `/createpickaxe` can no longer build a pickaxe the plugin ignores

`/createpickaxe` used to accept *any* pickaxe material. You could hand a player a fully enchanted
golden pickaxe, watch none of the enchants fire, and have nothing in the console explaining why — the
material simply was not in `supported-pickaxes`, so every listener skipped it.

It now tab-completes and accepts only the pickaxes you actually support, and names them if you type
something else:

```
That pickaxe is not supported! Allowed: DIAMOND_PICKAXE, NETHERITE_PICKAXE
```

### A typo in the starter pickaxe no longer breaks startup

`first-join-pickaxe.material` in `enchants.yml` used to throw during config load if the material name
was misspelled. It now falls back to your first supported pickaxe and logs a warning naming exactly
what was wrong.

The same warning appears when the material is a real pickaxe but is missing from
`supported-pickaxes` — which used to hand every new player a starter pickaxe that silently did
nothing at all.

### Smaller things

- The Enchants help page advertised `/givepickaxe`, a command that was never registered. It now shows
  `/createpickaxe`, which is the command that actually does the job.
- "You do not have any diamond pickaxe!" now reads "You do not have a supported pickaxe!", since the
  supported type is no longer necessarily a diamond one.

See [config.yml](https://github.com/Drawethree/X-Prison/wiki/config.yml).

---

## X-Prison Coinflip Addon 2.0.0 — Provably fair, exact to the digit 🪙 (2026-08-24)

> Requires X-Prison **2026.3.4.1** or newer. Distributed as `X-Prison-Coinflip-2.0.0.jar`, placed in
> `plugins/X-Prison/addons/`. Your existing win/loss records are carried over automatically.

A rework of the whole addon. Three things were wrong underneath it, and the rest follows from
fixing them.

### Amounts are exact again

Every amount in 1.0.x was a `double`. That is fine up to about nine quadrillion and silently wrong
above it — which is exactly where OP-scale prison economies live. A wager of
`100,000,000,000,000,000,000` could not be represented at all, so it was stored and paid out as
whatever the nearest representable number happened to be.

Everything is now exact `BigDecimal`, end to end: the wager, the pot, the house cut, the payout,
and every running total. A wager of a hundred quintillion moves a hundred quintillion, digit for
digit.

Amounts also render in three spellings wherever they appear, so a lore line can pick whichever
reads best:

```yaml
- "<gold>| <gray>Amount: <yellow>%amount_long% %currency% <gold>(%amount_short%)"
# renders as: Amount: 100,000,000,000,000,000,000 Tokens (100Q)
```

`%amount_short%` uses the suffix ladder configured in your `config.yml`, so Coinflip reads the same
way as every other menu on your server.

### It now starts on SQLite

`CREATE TABLE … BIGINT AUTO_INCREMENT` is MySQL syntax. SQLite rejects it outright, so the addon
could never create its tables on a SQLite server. Ids are now handed out in Java, the way every
other X-Prison table does it, and the schema is verified against H2, SQLite and MySQL on every
build.

A short numeric id is also what makes `/cf verify 4417` something a player can actually type.

### Nothing may multiply a pot

A coinflip pot is not income. It is currency two players already owned, taken from both and handed
to one of them. A plugin that multiplies it on the way through prints money out of nothing — and
the same applies to a refund, which would hand back more than it took.

Coinflip now pins its own payouts and refunds to the exact figure it calculated. Anything that
tries to change them is undone and named once in the console:

```
[Coinflip] Another plugin changed a coinflip COINFLIP_WIN from 1900 to 3800 tokens.
Coinflip has put it back: a pot is currency that already existed, so scaling it would create
currency out of nothing. Restrict that plugin's multiplier to mining causes.
```

The currency's own `max-amount` cap is still respected — a join is refused up front if the pot
would not fit in either player's account, rather than the winner quietly receiving less than they
staked.

### Provably fair

Every flip can now be checked by the players in it, without trusting the server.

When a game is posted the server picks a secret and publishes only its SHA-256 hash — so it is
committed to an answer before it knows who will join. Both players contribute a seed of their own,
and the outcome is `HMAC-SHA256(serverSeed, clientSeed)`. Once the coin lands the secret is revealed.

Each game carries a short id — eight hex characters, like `bd71e2e9` — shown on its head next to the
**full** committed hash, wrapped over two lines. It is shown in full on purpose: half a hash proves
nothing.

```
/cf verify bd71e2e9
```

prints the hash, the seed, the client seed and the roll, then re-runs the whole calculation and
reports whether it still checks out. A player can do the same arithmetic themselves and get the same
answer. `/cf fair` toggles the hash and seed onto every result message.

### Your own seed

```
/cf seed <text>
```

sets the seed you contribute; `/cf seed` shows it and `/cf seed reset` clears it. A player who has
not set one contributes their UUID.

The composed client seed is `<challengerSeed>:<accepterSeed>:<gameId>`, so both sides are in it.
Only the joining player's half is genuinely unpredictable to the server — it committed before it
knew who would join — but including the challenger's means neither player can be told their seed
did not count. Changing a seed cannot be used to fish for a good roll: the roll needs the server
seed, and all anybody has before the flip is a hash of it.

Flips stay checkable for `fair.retention-days` (7 by default). **Win/loss totals are never pruned**,
so a player's record does not shrink when their oldest flips age out.

### Statistics, per currency

A new Statistics screen shows one icon per currency — drawn as that currency's own item, so the row
reads like the rest of the server — with wins, losses, ratio, amount won, amount lost, taxes paid
and biggest win. `/cf stats [player]` prints the same figures as text.

Servers running an economy bridge (the Vault hook, CoinsEngine) register the same money twice, once
natively and once by the bridge. Coinflip now collapses those into one row instead of listing Money
twice and splitting one player's record across both.

### Responsible gambling

```
/cf excludeself <currency> <days>    shut yourself out of one currency
/cf excludeselfpermanent            shut yourself out of everything, for good
/cf unexclude <player>              admin only, lifts every exclusion
```

Exclusion is **per currency**: somebody who wants to stop wagering their tokens has not necessarily
decided to stop wagering everything. The permanent form is the exception and covers the lot.
`self-exclusion.max-days` is a cap rather than a clamp — a request above it is refused and names the
maximum, rather than silently becoming something shorter than was asked for.

Both go through a confirmation screen, both cancel any game the player has up in that currency and
refund it, and both survive a restart. A timed exclusion cannot be cut short by re-triggering it.
There is deliberately **no button for this in the menu** — it is not something to click past on the
way to a wager.

### Games no longer expire

A game has no timer. It stays up until somebody takes it, its owner runs `/cf cancel`, or its owner
disconnects — in which case it is closed quietly and the wager handed straight back. That removes a
whole class of problem: there is no timer that can fire against a game somebody is already joining.

Crash safety follows the same principle. The wager is taken **before** the game is recorded, so a
row that exists was always paid for and refunding it can never create currency. The round is
recorded **before** the winner is paid, so a payout lost to a shutdown is completed on the next
startup rather than vanishing. A game interrupted mid-join refunds both sides.

### Menus

One menu, not three. `/cf` opens a paginated board of every open game — public, so everyone sees
every one of them — with the info book, the Statistics screen and your own game across the top.
Games are posted with `/cf create <currency> <amount>` and taken down with `/cf cancel`.

The result screen is now a **reel**: a strip of both players' heads sweeps across the window and
slows to a stop with the winner under the marker, the way a slot machine settles. The strip is built
backwards from a decision that has already been made — the round is resolved, recorded and paid
before the menu exists — so skipping it, closing it or logging out mid-spin costs a player the
spectacle and nothing else.

Two long-standing menu bugs went with the rework:

- **Clicking a game could join a different one.** The list was rendered once and read again on
  click, indexed by slot. A game leaving the list in between shifted everything after it up by one,
  so a player clicked the head they could see and joined somebody else's game for somebody else's
  amount. Each item's click handler now closes over its own game id — there is no index left to go
  stale.
- **Help was a hand-written block of lines.** It is now built from the commands themselves and
  paginated, so it cannot drift from what the addon does, and a player only sees the lines they have
  permission to run. The page count is worked out after that filtering, so the footer never promises
  a page that turns out to be empty.
- **Item names and lore rendered italic.** Minecraft italicises custom item text unless the style
  says otherwise, and the flag was being lost when text was rendered twice. Names and lore are now
  written once, from the config source.

### Commands

| Command | Permission | What it does |
|---|---|---|
| `/cf` | `xprison.coinflip.use` | Open the board |
| `/cf create <currency> <amount>` | `xprison.coinflip.use` | Put a coinflip up |
| `/cf cancel` | `xprison.coinflip.use` | Take yours back down |
| `/cf join <player>` | `xprison.coinflip.use` | Join the coinflip that player has up |
| `/cf seed [seed]` | `xprison.coinflip.use` | View or set the seed you contribute |
| `/cf stats [player]` | `.use` / `.stats.others` | Your record, currency by currency |
| `/cf top <currency> [page]` | `xprison.coinflip.use` | Who is up on the house |
| `/cf help [page]` | `xprison.coinflip.use` | The command listing, paginated |
| `/cf fair` | `xprison.coinflip.use` | Toggle fairness details on results |
| `/cf verify <id>` | `xprison.coinflip.use` | Check a flip for yourself |
| `/cf excludeself <currency> <days>` | `xprison.coinflip.use` | Shut yourself out of one currency |
| `/cf excludeselfpermanent` | `xprison.coinflip.use` | Shut yourself out for good |
| `/cf unexclude <player>` | `xprison.coinflip.admin` | Let somebody back in |
| `/cf reload` | `xprison.coinflip.reload` | Reload every config file |

`xprison.coinflip.bypass.limits` ignores wager minimums and maximums;
`xprison.coinflip.bypass.tax` pays no house cut.

### Upgrading from 1.0.x

Drop the new jar in and restart. On first startup the addon reads your old `xprison_coinflip_history`
table, folds every round into the new tables and into each player's running totals, then renames the
original to `xprison_coinflip_history_legacy` — kept, not dropped, so nothing is lost if anything
reads wrong. Any wager left open by the old version is refunded on that same startup. Migrated flips
carry no fairness proof, because those flips were never provably fair; `/cf verify` says so plainly
rather than pretending otherwise.

Game ids are eight hex characters rather than sequential numbers, so `xprison_coinflip_games` and
`xprison_coinflip_rounds` are keyed on text. A database written by an earlier build of 2.0.0 is
brought forward automatically: the games table is rebuilt after the refund pass has emptied it, and
the rounds table — settled history — is copied across with its original rows parked under
`xprison_coinflip_rounds_numeric_id` rather than dropped.

**Removed:** `/cf challenge <player>` and targeted challenges — every game is public now. The
in-menu Create screen, along with its preset buttons and chat prompt; games are posted by command.
`challenge-expiry-seconds` and `house-cut`, replaced by per-currency `tax` rates.

**Config files are never rewritten.** A setting a later version adds falls back to the copy bundled
in the jar and is named once in the console, so your comments and edits survive every update.

See [Coinflip](https://github.com/Drawethree/X-Prison/wiki/Coinflip).

---

## XPrison Armors 1.0.5 — The set multiplier applies to income only ⛏️ (2026-08-24)

### An armour set was multiplying every currency a player received

`PlayerCurrencyReceiveEvent` fires for every credit X-Prison makes, not just mining payouts, and the
armour listener had no filter on it. A player in a full set therefore had their multiplier applied
to things that are not income at all:

- an admin running `/currency give Steve 1000000` handed over more than they typed
- a coinflip pot paid to its winner was inflated — currency two players already owned, multiplied
  into currency nobody had
- a refunded wager came back larger than it went in
- one player paying another arrived scaled

All four create currency out of nothing. Which credits count as income is now configurable, and
defaults to the two mining causes:

```yaml
multiplier-causes:
  - MINING
  - MINING_OTHERS
```

Any X-Prison `ReceiveCause` key works here, including ones registered by addons. The option is added
to your `config.yml` automatically on update.

> **Check your economy after updating.** If your server has been running a full armour set for a
> while, admin grants and player-to-player payments have been inflated for as long as that has been
> true.

### Multipliers no longer round OP-scale payouts

The multiplier was applied with `double` arithmetic. Above roughly nine quadrillion a `double` stops
representing whole numbers, so a large payout was rounded on its way through. It is now exact
`BigDecimal`, matching the rest of X-Prison.

---

## X-Prison 2026.3.4.2 — Level-ups now tell players what they are mining towards ✅ (2026-08-22)

### The next enchant unlock, on every level-up

Enchants can be locked behind a pickaxe level with `pickaxeLevelRequired` in the enchant's JSON, but
nothing ever told a player what that grind was actually *for*. A level-up just said "you leveled up",
and finding the next locked enchant meant scrolling the pickaxe menu hunting for greyed-out icons.

Every level-up is now followed by a line naming the next enchant the player will unlock, the currency
it is bought with, and exactly how many levels are left:

```
PICKAXE » Your pickaxe has leveled up to level 1666!
> You will unlock Solar Flare (Gems) in 134 levels!
```

X-Prison picks whichever **enabled**, level-gated enchant unlocks soonest above the player's new level
— enchants added by addons included — so the teaser always points at the very next thing on the
ladder. Once there is nothing left to unlock the line simply disappears, so players at the top of the
curve are never nagged with a dead target.

The enchant is shown in its own colours, and `%currency%` prints the currency's **display name**
(`Tokens`, `Gems`, or whatever you named your custom currencies), not its internal key.

### Configuring it

The new message lives under `messages` in `pickaxe-levels.yml` and is added to your config
automatically on update:

```yaml
messages:
  pickaxe-next-unlock: '<dark_gray>> <white>You will unlock %enchant% <dark_gray>(<aqua>%currency%<dark_gray>) <white>in <yellow>%levels% <white>levels!'
```

| Placeholder | Returns |
|-------------|---------|
| `%enchant%` | The enchant's display name, with its own colours |
| `%currency%` | Display name of the currency the enchant is bought with |
| `%levels%` | How many more pickaxe levels are needed |
| `%required_level%` | The pickaxe level the enchant unlocks at |

Set `pickaxe-next-unlock: ''` to switch the extra line off and keep the old single-line behaviour.

Nothing was added to the mining hot path — the lookup only runs when a level-up actually fires.

See [Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels).

---

## X-Prison 2026.3.4.1 — The Skins menu returns to the menu it was opened from ✅ (2026-08-20)

### Closing Pickaxe Skins no longer drops you out of the menus

Opening **Skins** from the pickaxe menu was a one-way trip: pressing `ESC` in the skins menu, or
applying a skin, dropped the player straight back into the game. Every other sub-menu — Disenchant,
Pickaxe Settings, the Pickaxe Slot picker, Pickaxe Quality — already returned to the pickaxe menu,
so this was the odd one out.

The skins menu now remembers where it was opened from:

- Opened from the **pickaxe menu** → closing it, applying a skin or clicking **Reset Skin** reopens
  the pickaxe menu, already showing the freshly skinned pickaxe.
- Opened from the admin **`/createpickaxe`** menu → closing it reopens the creator, with the pickaxe
  still held by the menu rather than left in the inventory.
- Opened with **`/skins`** → unchanged, it simply closes.

Nothing to configure, and no config changes are needed.

See [Pickaxe Skins](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Skins).

---

## X-Prison 2026.3.4.0 — Proc counts in lore, a menu that shrinks as you finish it, and menu polish ✅ (2026-08-17)

### `%activations%` — how many times an enchant has procced

Your pickaxe has been counting every enchant proc all along — it is what feeds the prestige progress bar — but the number could not reach the menu lore. Now it can, as an **`%activations%`** placeholder for any enchant icon:

```yaml
enchant_menu:
  item:
    lore:
      - ' <yellow>▎</yellow> <white>Times Procced: </white><yellow>%activations%</yellow>'
```

It works in the pickaxe menu, the disenchant menu and both lores of the per-enchant upgrade menu, and is thousands-separated. The count lives on the pickaxe, so each pickaxe keeps its own tally, and it always agrees with `%prestige_progress%` on prestige-enabled enchants because both read the same number.

It is deliberately **not** in the default lore: passive enchants such as Fly, Haste and Night Vision never proc and would sit at `0` forever, so where the line belongs is your call.

Nothing was added to the mining hot path — the counter was already being written on every proc. If you already use `%xprison_enchant_activations_<enchant>%` through PlaceholderAPI, that is unchanged.

### Hide Maxed Enchants

A late-game pickaxe menu is mostly `MAX` badges, burying the few enchants a player is actually still buying. There is now a **Hide Maxed Enchants** toggle in **Pickaxe Settings** (`pickaxe_settings.hide_maxed_toggle`, slot 30 by default).

Switch it on and finished enchants drop out of the pickaxe menu — and the survivors **close up the gaps** instead of leaving a grid full of empty panes.

An enchant only counts as finished when there is nothing left to do with it: it must be at max level, **and** if it has prestige, its prestige must be maxed too. So a maxed enchant sitting ready to prestige never disappears, which would have taken its prestige button with it. Enchants with no level ceiling are never hidden.

Like every pickaxe setting it is stored per pickaxe, and it defaults to **off**, so nothing changes for anyone until a player turns it on. Set the starting state for new pickaxes with `pickaxe_settings.default-states.hide-maxed`. The refund menu and the admin `/createpickaxe` menu always list every enchant.

### The pickaxe menu remembers your category

Opening the Gem enchants, clicking an enchant and closing its upgrade menu dropped you back on Token enchants. The same happened returning from the refund menu, Pickaxe Settings, the Pickaxe Slot picker and the Pickaxe Quality menu — the pickaxe menu always reopened on the first category tab.

It now reopens on the category you were actually browsing, so working through one currency's enchants no longer means re-selecting the tab after every purchase.

### Enable / disable all enchant notifications

The **Enchant Notifications** menu has a new one-click switch for the whole list (`enchant_notifications.toggle_all_item`, slot 46 by default).

It follows the list's current state: while at least one notification is on it reads **DISABLE ALL** and silences everything; once they are all off it flips to **ENABLE ALL**. The lore supports `%enabled%`, `%disabled%` and `%total%` for live counts, and all flags are written to the pickaxe in one pass.

See [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings), [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants) and [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml).

---

## X-Prison 2026.3.3.1 — Mark the selected enchant category ✅ (2026-08-17)

### `%selected%` in the currency category buttons

The Tokens / Gems / Money buttons at the bottom of the pickaxe menu gave no indication of which category was currently on screen. There is now a **`%selected%`** placeholder you can put in their `name` or `lore`, rendering one of two configurable texts:

```yaml
enchant_menu:
  currency-status:
    selected: '<italic:false><green><bold>SELECTED</bold></green>'
    unselected: '<italic:false><gray>Click to view this category</gray>'
  currency-enchants-items:
    tokens:
      name: '<yellow><bold>Token Enchants</bold></yellow>'
      lore:
        - '%selected%'
```

The category you are viewing reads **SELECTED** in green; the others keep saying *Click to view this category*. Set either value to an empty string and the `%selected%` line disappears for that state rather than leaving a blank gap in the tooltip.

The disenchant menu has its own `disenchant_menu.currency-status`, and both admin menus follow their player-facing counterparts.

**On an existing server**, add `%selected%` to the `lore` (or `name`) of your `currency-enchants-items` yourself — your current lore is never overwritten on update, so nothing changes until you do. The `currency-status` block is added to your config automatically.

See [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants) and [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml).

---

## X-Prison 2026.3.3.0 — Paginated enchant menus 📖 (2026-08-17)

### The enchant menu now has pages

The pickaxe menu fitted roughly 20 enchants per currency tab, and the Tokens tab already used 17 of them. Add a few addon enchants on top and you simply ran out of room.

**Every enchant menu now paginates.** Add as many enchants as you like to Tokens, Gems or Money and the menu grows to fit. Page arrows appear at the bottom as soon as there is a second page and stay hidden while everything fits on one, so a small setup looks exactly as it always did.

This covers all four menus: the pickaxe menu, the disenchant menu, and both of their admin counterparts.

You keep full control of the layout. Each enchant still sits in the `slot` from its own file in `enchants/`, and there is a new optional `page` beside it:

```json
"gui": {
  "slot": 34,
  "page": 1
}
```

Leave `page` out and the enchant stays on page 1, exactly where it is today. The disenchant menu has its own `refund.guiPage`, so the two menus can be arranged independently.

### Enchants can no longer go missing

Two enchants asking for the same slot used to mean **one of them was simply invisible** — and because the order came from a hash map, *which* one vanished could change between restarts. A slot number that did not exist in the menu was worse: it stopped the whole menu from opening, leaving only a generic `Error redrawing GUI` line in console.

Both are fixed. Any enchant that cannot get the slot it asked for is now placed in the next free one and pushed onto a later page if needed. If you install addons whose enchants happen to claim the same slot, you will see all of them. When two enchants want the same slot, the one with the lower `id` keeps it and the other moves — stable across restarts, so your layout will not shuffle on its own.

### New options

Two per menu in `enchants.yml`, under both `enchant_menu` and `disenchant_menu`:

- **`enchant_slots`** — which slots hold enchant icons, and the order overflow fills them. Defaults to the middle four rows (slots 9-44).
- **`previous_page`** / **`next_page`** — the page arrows, supporting `%page%` and `%total_pages%` in their name and lore.

Turning a page plays a soft button click rather than the level-up chime used for purchases. It is configurable with the other feedback sounds via `feedback.sounds.click` in `config.yml`.

### Upgrading

If you use the **EchoBooster**, **ClusterBomb** or **LuckyBlock** addons, their icons used to sit on the bottom row beside the currency tabs (slots 51-53), which is outside the default grid — slot 53 is now where the next-page arrow goes. They move into the main grid with everything else. To pin them back, add those slots to `enchant_slots`, or give the enchant a `slot` inside the grid in the addon's own file.

Your addons do not need updating.

See [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants), [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml), [Creating Custom Enchants](https://github.com/Drawethree/X-Prison/wiki/Creating-Custom-Enchants) and [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API).

---

## X-Prison 2026.3.2.6 — Colourable enchant upgrade menu title 🎨 (2026-08-16)

### `%enchant_plain%` for the upgrade menu title

Putting a colour around `%enchant%` in the `enchant_upgrade_menu` title looked like it did nothing:

```yaml
enchant_upgrade_menu:
  title: '<dark_gray>%enchant%</dark_gray>'   # still showed the enchant's own colour
```

That is because `%enchant%` inserts the enchant's display name **together with the colours from its own enchant JSON** (`<yellow>Blessing</yellow>`, `<light_purple>Block Booster</light_purple>` ...), and that inner colour always wins over the one written around it.

There is now a second placeholder, **`%enchant_plain%`**, which inserts the name *without* its colours — so the colour you write in the title is the colour you get:

```yaml
enchant_upgrade_menu:
  title: '<dark_gray>%enchant_plain%</dark_gray>'   # every enchant's menu title is dark gray
```

`%enchant%` keeps working exactly as before, so nothing changes for existing configs. See [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants) and [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml).

---

## X-Prison 2026.3.2.5 — Max-level crash fix, auto-smelt everywhere, correct MAX pricing 🧨 (2026-08-16)

### `/pickaxelevel set` to the max level could kick everyone

Setting a player to the **highest** configured pickaxe level could disconnect every player on the server.

The cause was the progress bar in the pickaxe lore. A pickaxe on the last level has no "next level" to work towards, and if its stored EXP was still below that level's requirement the bar was drawn from a negative progress value. Nothing capped the result, so instead of the ~20 characters you configured the plugin built a bar of **hundreds of millions** of characters and put it in the item's lore — which no client can receive. That is why the lore turned into an endless wall of `|`, and why raising `max-level` to 101 appeared to fix it: level 100 was no longer the last level, so the numbers stayed small enough to survive.

Progress bars are now always exactly the length you configured, and a pickaxe on the max level shows a **full** bar. The fix covers every progress bar in the plugin — [Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels), [Ranks](https://github.com/Drawethree/X-Prison/wiki/Ranks), [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges) and the `%xprison_prestige_progress_bar%` placeholder.

### Auto-smelt now applies to enchants and bombs

The `auto-smelt` option in [autosell.yml](https://github.com/Drawethree/X-Prison/wiki/autosell.yml) only ever worked on blocks a player broke **by hand**. Blocks broken by an area enchant — Explosive, Jackhammer, Nuke, Layer and every AoE enchant from the add-on packs — went into the inventory raw, ignoring your smelt map entirely.

Auto-smelt is now applied to every drop that lands in a miner's inventory, no matter what broke the block:

```yaml
auto-smelt:
  enabled: true
  map:
    STONE: COBBLESTONE
    IRON_ORE: IRON_INGOT
```

Two things worth knowing:

- **Auto-smelt never changes AutoSell earnings.** Blocks sold through [AutoSell](https://github.com/Drawethree/X-Prison/wiki/AutoSell) are priced by block type and are never turned into items, so keep pricing the raw block. The setting matters for players who collect their drops.
- Turning auto-smelt **off** and reloading now properly clears the loaded mappings — previously they stayed in memory until the next restart.

### "Buy Max" no longer overcharges

Buying an [enchant](https://github.com/Drawethree/X-Prison/wiki/Enchants) with the **MAX** button charged noticeably more than buying the same levels in smaller steps — going from Fortune 0 to Fortune 50 cost roughly **double** what it should have, and the steeper your cost curve, the worse the gap became.

The cause was an off-by-two in the max-purchase calculation: it charged you for the two levels *above* each level you were buying. On a curve like `baseCost * pow(1.5, level)` that works out to an exact 2.25× overcharge.

MAX now charges exactly the same total as buying those levels one at a time, and no longer bills for a level past the enchant's maximum.

No configuration changes are needed for any of the above.

---

## X-Prison 2026.3.2.4 — Silent database failures are now impossible to miss 🛟 (2026-08-11)

On rare occasions an H2 database can end up in a state where it stops accepting **any** writes while still answering reads perfectly. The server looks completely healthy, players keep playing, and every save quietly fails — quests, currency, ranks, gangs and enchant data all discarded until the next restart. Until now the only sign was a wall of near-identical `Failed to execute batch` errors that was easy to scroll past.

X-Prison now recognises that specific H2 failure and replaces the spam with a single, unmissable banner:

```
============================================================
DATABASE HAS STOPPED ACCEPTING WRITES

H2 rejected a write with "an old transaction with the same id is still open".
This is an internal H2 storage state, not a problem with the query itself.
Reads keep working, so the server looks healthy, but every insert and update
now fails - quests, currency, ranks, gangs and enchant data are being lost.

What to do:
  1. Restart the server. That is the only way to resume saving player data.
  2. Check free disk space - a full disk is the most common cause.
  3. Scroll up to the FIRST database error in this log. That earlier error is
     the real cause; this one is only its aftermath.

Player data changed since this point will not survive the restart.
============================================================
```

Further failures are suppressed, with a one-line reminder every 200 discarded saves so the problem stays visible without drowning your log.

**If you ever see this banner:** restart the server as soon as you can, then check your disk space. The state clears completely on restart. The most common trigger is a host running out of disk mid-write, so it is worth confirming you have headroom.

See [FAQ & Troubleshooting](https://github.com/Drawethree/X-Prison/wiki/Frequently-Asked-Questions---Troubleshooting#general).

---

## X-Prison 2026.3.2.3 — Drop-key compatibility fix 🖱️ (2026-08-07)

If another plugin repurposes the drop key — X-PrivateMines' mine-reset hotkey is the common case — X-Prison no longer shows a misleading "you can't drop your pickaxe" message every time it is pressed. When another plugin has already cancelled the drop the pickaxe never leaves the inventory, so there is nothing for X-Prison to block.

---

## X-Prison 2026.3.2.2 — Lucky Block drop tables 🍀 (2026-08-04)

Lucky Blocks used to be all-or-nothing: every matching block a player mined ran every command on its list. You can now give a Lucky Block a trigger chance and build a proper weighted drop table for it, straight from [blocks.yml](https://github.com/Drawethree/X-Prison/wiki/blocks.yml).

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

- `chance` — % chance (0–100) that mining the block is lucky at all. Defaults to `100`, so nothing changes until you lower it.
- `pick-one` — `true` draws exactly one reward, weighted by its `chance` (a `70`/`29`/`1` table drops those rewards 70%, 29% and 1% of the time). `false` rolls every reward independently, so several can land on the same block.
- Each reward can carry its own `messages` and `sound`, so a jackpot announces itself differently from a common drop. `%player%` and `%block%` are replaced in commands and messages alike.
- **Your existing config keeps working untouched.** The old list-of-commands form is still valid and still fires every time, and your current lucky blocks are carried over automatically on update.

### Lucky Blocks now work with ItemsAdder, Nexo and Oraxen blocks 🧱

Lucky Blocks were the last part of X-Prison still limited to vanilla materials. A lucky-block key can now be a custom block id — the same ids you already use in mine palettes and sell prices:

```yaml
lucky-blocks:
  nexo:ruby_block:
    chance: 5.0
    rewards:
      - 'tokens give %player% 1000'
  myitems:sapphire_ore:     # ItemsAdder uses its own namespace:id
    chance: 2.5
    rewards:
      - 'gems give %player% 25'
```

Custom ids are matched exactly, so two custom blocks sitting on the same vanilla base block no longer share one lucky-block entry. Servers that configure no custom lucky blocks keep the original material-only lookup on the block-break path, so there is no mining performance cost.

### Lucky Blocks finally tell the player what happened 💬

Mining a Lucky Block now sends the new `lucky_block_reward` message from `blocks.yml`, unless the reward that fired defines its own `messages`. The old `lucky_block_mined` key was never actually sent by the plugin and had a placeholder that could not be filled — it is replaced and can be deleted from your config.

Full reference: [Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks#lucky-blocks) and [blocks.yml](https://github.com/Drawethree/X-Prison/wiki/blocks.yml).

---

## X-Prison 2026.3.2.1 — Auto Sell config resilience 🛡️ (2026-08-02)

A sell region in `autosell.yml` that was missing its `world:` line took the **entire Auto Sell module** down on startup — no sell prices, no `/sellall`, no autosell toggle — with only a stack trace in the console to explain it.

- A region with a missing or blank `world:` is now **skipped with a clear warning naming the region**, and every other region and your global sell prices load normally.
- `auto-smelt: true` with the `auto-smelt.map` section deleted no longer fails the module either — you get a warning instead.

Remember that every entry under `per-region-sell-prices` needs both a `world:` and the region name matching a WorldGuard region in that world — see [autosell.yml](https://github.com/Drawethree/X-Prison/wiki/autosell.yml). Nothing else changed; if your config was already valid, this build behaves exactly like 2026.3.2.0.

---

## X-Prison 2026.3.2.0 — Open any menu for another player 🧍 (2026-07-30)

**Every X-Prison menu can now be opened on another player's screen**, which is what you need to put a menu behind an NPC. Point a Citizens (or ZNPCs, Fancy NPCs, …) NPC at a console command and the menu opens for whoever clicked it, using their own data and fully interactive for them.

Commands that take no arguments accept the player name directly:

```
/rankgui <player>       /prestigegui <player>     /rebirthgui <player>
/daily <player>         /autominer <player>       /skins <player>
/enchantmenu <player>   /disenchant <player>
```

Commands that already have sub-commands use the `open` keyword instead:

```
/battlepass open <player>       /quests open <player>      /gang open <player>
/pickaxequality open <player>   /mines list <player>
```

- **New permission `xprison.menu.other`.** The console always has it, so NPCs work with no permission setup at all. Grant it to a staff rank if you also want your team to open menus for players in-game.
- **New `menus:` section in `config.yml`** holding all four messages and an `open-for-others` switch to turn the feature off.
- Permissions are checked against the player who *sees* the menu, so opening `/daily` for someone who lacks `xprison.dailyrewards.use` is correctly refused.
- `/enchantmenu`, `/disenchant`, `/skins` and `/pickaxequality` read the **target's** pickaxe, so an NPC-driven enchant menu behaves exactly like the player typing the command themselves.
- Opening a menu for somebody else confirms it in chat; the console stays silent, so NPC clicks do not flood your log.

Full syntax table and an NPC setup example: [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions#opening-menus-for-other-players-npc-support).

Nothing changes if you do not use this — every command behaves exactly as before when a player runs it on themselves.

### Black Market add-on 1.1.0

`/blackmarket open <player>` does the same for the [Black Market](https://github.com/Drawethree/X-Prison/wiki/Black-Market), using the target's balances, permissions and purchase limits. The existing admin `/blackmarket open` (force the market open) is unchanged — the two are told apart by whether you name a player. **Requires X-Prison 2026.3.2.0 or newer.**

---

## X-Prison Dashboard Addon 1.4.0 — Core parity 🎛️ (2026-07-29)

**Requires X-Prison 2026.3.1.9 or newer.** On an older core the addon still starts, but X-Prison warns on startup and **applying a pickaxe skin from the panel will silently do nothing** — that fix ships in 2026.3.1.9. Everything else works on 2026.3.1.8.

X-Prison shipped a lot between 2026.2.9.x and 2026.3.1.9, and the Dashboard had fallen behind. This release closes the gap: every module the plugin ships is now visible and manageable from the browser.

### Pickaxe Quality ⛏️

The [Pickaxe Quality](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Quality) module has been in X-Prison since 2026.3.1.0, and the panel could not see it at all. There is now a **Pickaxe Quality** page showing the full tier ladder — cost, required pickaxe level, permission and every currency multiplier per tier — plus editors for the tier formula and for individual tier overrides.

The ladder shown is the one X-Prison itself computed, not a copy of the formula re-evaluated in the browser, so what you see is what your players get.

Each player's tier is on the new **Pickaxe** tab of their profile, where you can also set it.

### Pickaxe Skins & Pickaxe Levels

- **[Pickaxe Skins](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Skins)** — browse the catalogue, edit names, descriptions, multipliers, permissions and custom model data, and apply or clear a skin on a player's pickaxe.
- **[Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels)** — edit the XP curve, which XP sources count, XP per block (with the material picker, custom blocks included) and per-level rewards.

The levels editor refuses an `exp_required` above the generated curve and tells you the value it expected. A ladder that does not increase makes X-Prison discard `levels-formula` entirely and fall back to the hand-written list — a silent failure that is very hard to diagnose after the fact.

### Logs 📄

Read `latest.log`, `errors.log`, `debug.log` and rotated archives straight from the browser — no SSH, no file manager. Filter by level, search the text, choose how many lines to tail, turn on auto-refresh, and download any file. Compressed `.gz` rolls are read transparently.

Log access is its own permission and is **not** granted to demo accounts, since logs contain player names, UUIDs and file paths.

### Live Mining 📊

See who is mining right now, how many blocks they have broken, what they have earned and which enchants are firing.

These figures are a rolling window over players who are **currently online** — the same window [Mining Stats](https://github.com/Drawethree/X-Prison/wiki/Mining-Stats) uses for the mining summary, 60 seconds by default. The counters reset at the end of every window, and the page says so rather than presenting them as session or lifetime totals. Players who have not mined show "Not mining" instead of a misleading zero.

The mining summary and Mining HUD settings are editable on the same page.

### Gang management

Gangs could only be disbanded. You can now **set or add gang value**, **kick members** and **transfer ownership**. Two new leaderboard tabs as well: **Gangs** by value, and **Auto Miner Time**.

### Mine management

**Rename** a mine, change its **reset interval**, or **delete** it. Deleting asks you to type the mine name first, since it shares a permission with far less destructive edits.

Renaming warns you that AutoSell sell regions are keyed by mine name and cannot be renamed with the mine, so the sell region will detach.

### Settings — Logging & History

Two new Settings tabs. **Logging** covers everything in [`logging.yml`](https://github.com/Drawethree/X-Prison/wiki/logging.yml) — rotation, retention, and the separate error and debug files. **History** covers retention, the in-game view limit, and which events are recorded at all.

### Season Reset, rebuilt

Season Reset used to work by running console commands. That made it fragile: when X-Prison renamed or removed a command, the matching option silently stopped working — which is exactly what happened to the weekly-blocks option.

It now calls X-Prison's API directly, and two long-standing bugs went with the change:

- **Ranks** assumed a rank literally named `A` existed. It now resets to your configured default rank, whatever it is called.
- **Currencies** guessed a command name from the currency name. Any currency without a matching command was skipped **without warning**. All currencies are now reset properly.

Four new operations: **Battle Pass progress**, **Battle Pass new season**, **Quests** and **Daily Rewards**.

The list of operations is served by the plugin, so the panel can no longer offer something your server does not support, and operations whose module is disabled appear greyed out instead of failing halfway through a run.

### Live updates

The activity stream now also carries rank ups, prestiges, rebirths, pickaxe level ups, pickaxe quality upgrades, Battle Pass tier ups, quest completions, and gang creation and disbanding.

Currency gains are deliberately **not** streamed — on a busy mining server that fires many times a second per player and would crowd out everything else.

### Fixes

- **Live updates never actually worked.** The event stream opened, authenticated, and was then closed again immediately, so no event ever reached the browser. The live player list on the home page and the automatic refresh after a mine reset have never functioned in any previous version. They do now.
- **Hex colours in display names** rendered with a stray `x` — a pickaxe level named `&x&F&F&D&7&0&0Gold` appeared as `xFFD700Gold`. Names are stripped correctly everywhere now.
- **Player history** loaded a player's entire history on every request and trimmed it in the browser. On a server with 30 days of retention that is tens of thousands of rows per page view. It is properly paginated now, with page controls on the History tab. The first page was also empty due to an off-by-one — also fixed.
- **The panel could edit the wrong pickaxe.** Players routinely carry more than one. The Pickaxe tab now lists **every** X-Prison pickaxe in the player's inventory with its slot, level and tier, and you choose which one to act on.
- **Settings sub-pages were not permission-checked.** The new Logging and History editors are now behind the same permission as the rest of Settings.
- **The live event stream ignored permissions.** Every signed-in account received every event regardless of what it was allowed to see. Events are now filtered per account, and the stream rejects half-finished 2FA logins and revoked sessions.

### Removed

- **The Enchant Creator has been removed.** It required a declarative-enchants API that is not part of any released X-Prison, so the page could never have worked against a real server — it failed as soon as it was opened. It will return if and when that feature ships in the plugin.

---

## 2026.3.1.9 — Pickaxe Skins API fix 🎨 (2026-07-29)

A single-fix release for add-on and plugin developers. **Nothing changes for players, and no configuration or data is affected.**

### Fix

- **`XPrisonPickaxeSkinsAPI.setPickaxeSkin` and `removePickaxeSkin` never applied anything.** Internally, applying a skin builds a *new* item rather than modifying the existing one — the in-game Skins menu handles that correctly, which is why skins have always worked for players. The public API method, however, discarded that new item, so any add-on calling the documented method got no error, no return value and no change to the pickaxe.

  Both methods now write the updated pickaxe back to the player's inventory themselves.

  The API's method signatures are unchanged, so **`X-PrisonAPI` does not move and no add-on needs recompiling** — existing add-ons simply start working. This was found while testing the Dashboard add-on, which is the first consumer to call it.

---

## 2026.3.1.8 — Fixes & housekeeping 🧹 (2026-07-28)

A maintenance release: a handful of long-standing defects, and the removal of two features that had stopped doing anything.

### Fixes

- **Season reset now clears global multipliers.** Resetting a module's player data wiped personal multipliers but left every global multiplier untouched, so boosts granted during the old season quietly carried into the new one. Both are cleared together now, in a single transaction.
- **`/blocks`, `/blocksadmin` and `/blockstop` were registered twice** on startup. Registered once now.
- **A failed database index is no longer silent.** Index creation ignored *every* error in order to stay quiet about indexes that already existed — which also meant a genuinely failed index (wrong column, missing table, insufficient permission) was never reported and simply never existed, leaving queries to get slower over time with no clue why. Only the "already exists" case is ignored now; anything else is logged as a warning.
- **SQLite now works out of the box.** The SQLite driver was never actually shipped, so `database_type: SQLite` only worked if your server jar happened to bundle it. It is loaded like the other database drivers now.
- **H2 version pinned consistently.** X-Prison was compiled against a newer H2 than it loaded at runtime. Both now name the same version — the one your existing database files were written with. **Your data is untouched and no migration is required.**
- **RobotFinder / VoucherFinder** print a single clear line saying the enchant lives in an add-on, instead of an alarming stack trace on every startup, if their old JSON is still sitting in your `enchants/` folder.

### Daily Rewards permission

`/daily` had no permission check at all. It is now controlled by **`xprison.dailyrewards.use`**.

**Nothing changes for existing servers** — the command stays available to everyone unless you explicitly deny that permission. A `no_permission` message has been added to `dailyrewards.yml` and will appear in your file automatically on update.

### Removed

- **`/mines migrate` has been removed**, along with its menus and the `mine_migration_*` messages in `mines.yml`. The feature had been non-functional for a long time: whichever plugin you named, it always answered that migration from it was unsupported. Leaving a command that cannot succeed in the help menus was worse than not having it.
- **`/value` has been removed.** It had been deprecated for some time. The same information is on the pickaxe in the enchant menu, and in the `%xprison_pickaxe_value%` placeholder.

### A note on Folia

X-Prison previously advertised Folia support that was never actually implemented — on a real Folia server it would not have worked. The claim has been withdrawn from the plugin and from this wiki rather than left to mislead. **Paper and Spigot are unaffected.** Proper Folia support is on the roadmap as its own piece of work.

---

## 2026.3.1.7 — X-Prison writes its own log file 📄 (2026-07-27)

X-Prison now keeps its own log in `plugins/X-Prison/logs/`, instead of only printing into the shared server console where its lines sit mixed in with every other plugin's. See the [Logging](https://github.com/Drawethree/X-Prison/wiki/Logging) page.

- **`logs/latest.log`** — everything X-Prison logged this session, timestamped, with the thread and source it came from, and with colour codes removed so the file is readable. **Add-on output is included too**, tagged `[Addon:Name]`, so you can see the core and the add-on side by side.
- **`logs/errors.log`** — warnings and errors only. This is the file to attach to a bug report. Stack traces are kept in full, `Caused by:` chains included.
- **`logs/debug.log`** — everything produced by `debug-mode: true` goes to its own file, so switching debug on no longer drowns out `latest.log`. Debug lines are marked `[DEBUG]` and carry the module that produced them in its own column. Set `debug-file.enabled: false` to fold them back in.
- **A summary at the top of every file** — X-Prison version, server version and platform, Java version, database type, how many modules are enabled and how many add-ons loaded. That is most of a support request answered before it is asked.
- **Automatic rotation and cleanup** — a new file is started when the current one passes 25 MB or the date changes, rolled files are compressed to `.gz`, and anything past 14 days (or over a 500 MB total) is removed. All configurable; it can never fill your disk.
- **`/xprison logs`** shows where the log is and how big it is. **`/xprison logs dump`** packages the logs plus a **credentials-redacted** copy of your `config.yml` into a single zip. Database credentials are masked in the log files themselves too, since JDBC drivers routinely put the connection string into their exception messages.

Everything is configurable in the new [`logging.yml`](https://github.com/Drawethree/X-Prison/wiki/logging.yml), and the whole thing can be switched off with `enabled: false`. Writing happens off the server thread, so logging never costs you TPS — if the disk cannot keep up, X-Prison drops lines and says so in the file rather than making the server wait.

Console output is unchanged, and no existing setting changes meaning: `debug-mode` in `config.yml` still controls what X-Prison *reports*, while `logging.yml` controls what is *written to disk*.

---

## 2026.3.1.6 — Paged Enchant Notifications 📖 (2026-07-27)

### Improvement: the Enchant Notifications menu now pages

With a lot of enchants installed (the bundled set plus add-ons such as Animated Enchants, Cluster Bomb, Drill, Vanguard, Ascendant and Lucky Block), the **Enchant Notifications** sub-menu ran out of room: it filled the configured `slots` and everything after that was simply not shown, so those enchants could not be silenced at all.

The menu now splits across as many pages as it needs:

- **Previous Page / Next Page** buttons appear only when there is more than one page, and each one only while there is a page to go to in that direction.
- Enchants are listed in **enchant-ID order**, so a given enchant always sits in the same place — it does not move around between openings.
- Both buttons are fully configurable in `enchants.yml` under `enchant_notifications.previous_page` and `enchant_notifications.next_page` (slot, material, custom model data, name, lore). Their name and lore support the `%page%` and `%total_pages%` placeholders.

The new keys are added to your existing `enchants.yml` automatically on update — nothing to merge by hand. See the [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) page.

---

## 2026.3.1.5 — Pickaxe Settings 🛠️ (2026-07-26)

### New: a per-player Pickaxe Settings menu

Players can now fine-tune how their pickaxe behaves from a new **Pickaxe Settings** menu, opened with a button in the enchant menu. Every setting is stored **on the pickaxe itself**, so it travels with the tool and each player controls their own experience. New pickaxes start from the defaults you choose in `enchants.yml` (`pickaxe_settings.default-states`).

- **Last Minute Summary** — toggle the periodic "currencies earned from mining" summary on or off.
- **All Enchants Proc Message** — when on, a short message is shown every time any enchant on the pickaxe procs. Off by default.
- **Virtual Block Breaking** — when on, area-enchant procs pay out **without visually breaking blocks** (reward-only): the player still gets the full reward, the blocks stay standing, and the break does not advance the mine reset. Works for every area enchant, including the **Animated Enchants** packs, **Drill** and **Cluster Bomb**. Off by default.
- **Enchant Animations** — when off, the animations that play when an enchant procs are suppressed (less on-screen clutter / smoother client), while the enchant still fires and pays out. Covers every area enchant — the bundled effects and every add-on AoE enchant (Animated Enchants, Cluster Bomb, Drill) — plus Lucky Block, with no per-add-on setup. On by default.
- **Enchant Notifications** — a sub-menu listing every enchant that sends a proc message (Blessing, Charity, Double Blocks, area enchants). Each can be silenced individually — the enchant still procs and still pays out, only its message is turned off. Now also lists add-on enchants (Animated Enchants, Cluster Bomb, Drill, Vanguard, Ascendant, Lucky Block).

Everything is configurable: the menu layout, item icons, the message and the default states all live in `enchants.yml` under `enchant_menu.settings_item`, `pickaxe_settings` and `enchant_notifications`. A new permission `xprison.enchants.settings` gates the menu (allowed by default). See the [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) page.

---

## 2026.3.1.3 — Packet-Mine Performance Auto-Tuning ⚡ (2026-07-23)

### Automatic protection against a packet-mine lag trap

Some AoE / area enchants (Explosive, Layer, Nuke, Laser Beam — and every **Animated Enchants** add-on pack) can be configured with `useEvents: true`, which fires a full Bukkit block-break event for *every single block* an enchant destroys. On **packet mines** that setting does nothing useful — the mine is already told about the break directly — but it costs a huge amount of main-thread time when big enchants proc, which players feel as TPS drops and **high ping / lag spikes** while mining.

X-Prison now detects and defuses this automatically. When a packet-mines plugin is active, area enchants are optimised without any tuning on your part:

- **Per-block events are dropped where they're useless.** Any area enchant set to `useEvents: true` is transparently switched to the cheaper aggregate event — the mine is already told about the break directly. Everything you rely on (quests, battle pass, boosters, block statistics, mine reset) keeps working exactly as before, and it's logged once per enchant so you can see what happened.
- **Rewards are calculated in bulk.** Instead of pricing and handing out drops one block at a time, a proc now groups blocks by type and does the math once per type — the payout and items you receive are identical, with far less work per proc.
- **Redundant block clearing is skipped.** The mine no longer re-clears blocks the enchant already removed.

On normal (real-block) mines nothing changes, so per-block events still work where they're genuinely needed. All of this also applies to every **Animated Enchants** pack automatically — no add-on update needed.

Controlled by a single `optimize-packet-mining` option in [enchants.yml](https://github.com/Drawethree/X-Prison/wiki/enchants.yml) (**on by default**). Set it to `false` only if a third-party plugin specifically needs a per-block break event for packet-mined blocks.

### Smoother block clearing on real-block mines 🧱

The **Explosive**, **Layer/Jackhammer** and **Laser Beam** enchants now clear their blocks without triggering neighbour physics updates (matching how **Nuke** already worked). On normal (real-block) mines this removes a burst of redundant physics/lighting recalculation on every proc — less server work for the same result.

---

## X-Prison Pets Addon 1.3.0 — Enchant Pet 🐾 (2026-07-23)

### New: a pet that boosts your enchants

Pets could boost a currency or Pickaxe XP. They can now boost **enchant proc chance** — how often a chance-based pickaxe enchant fires while mining. Point a pet at the new `enchant_proc` boost-target and, while it is active, every one of that player's chance-based pickaxe enchants triggers a little more often. The bonus stacks, prestiges and honours the total-boost cap like every other pet, and is applied *before* the core clamps each enchant to its own ceiling — so it is correct whatever odds you have configured.

- Ships a ready-to-use **Enchant Pet** (an enchanted book, upgraded with tokens) in the default `pets.yml`.
- **Needs the [Enchants](https://github.com/Drawethree/X-Prison/wiki/Enchants) module.** An enchant pet configured while that module is off is reported at startup and by `/petsadmin validate`, the same way a pickaxe pet is when Pickaxe Levels is off — instead of silently doing nothing.
- **No cost when unused.** The enchant path only does work when at least one pet actually boosts `enchant_proc`; with none configured it is skipped entirely.

> `pets.yml` is never auto-merged, so the example `enchant_pet` is **not** added to an existing install — copy it from the shipped file, or define your own pet with `boost-target: enchant_proc`. See the [Pets wiki page](https://github.com/Drawethree/X-Prison/wiki/Pets#enchant-proc-boosts).

---

## 2026.3.1.2 — Enchant Pricing Overflow Fix & Never-Lose Bombs 🪙

### Fixed: buying many enchant levels at once could show a negative price 🪙

On high-level enchants with a steep, exponential cost curve (for example **Salary** near its max level), buying a large batch of levels — e.g. "buy 1000 levels" or **Buy Max** — could roll over into a **negative** amount, so instead of charging you it looked like it *paid* you (a message like "bought 1000 levels for -3.785Q Tokens").

The cause was an internal number overflow: enchant prices were tracked in a whole-number type that maxes out around 9 quintillion, and summing many top-tier levels blew past that limit and wrapped around. The entire enchant pricing pipeline — per-level cost, bulk-buy totals, refunds, Buy Max, and the pickaxe "value" display — now uses the same exact big-number math the currency balances already use, so prices stay correct at any scale no matter how expensive the enchant gets.

- Buying, Buy Max, and refunds are all charged/paid the true amount.
- Cost and refund figures shown in the enchant menus are exact, even past quintillions.
- Addon developers get a new precise `getCostAtLevelExact(...)` on the enchant API; the old `getCostAtLevel(...)` still works and now safely caps instead of overflowing.

### Fixed: bombs could destroy blocks with no reward 💣

When a **bomb** exploded, it always tried to auto-sell the broken blocks — even for players who had AutoSell turned **off**, and even for block types with no configured sell price. Any block that couldn't be sold was simply destroyed, so it looked like your loot had "disappeared." This was most noticeable inside packet (private/virtual) mines.

Bombs now behave exactly like the area enchants (Explosive, Nuke, etc.):

- **AutoSell ON** → blocks are sold for currency, as before (the `items_sold` message).
- **AutoSell OFF** → the broken blocks go straight into your **inventory** instead of vanishing (the new `items_collected` message).
- **No sell price** → the block is still given to your inventory rather than being lost.
- Works identically on both normal mines and packet/virtual mines.

> A new `items_collected` message was added to `bombs.yml`. Existing configs pick up the default automatically.

---

## 2026.3.1.1 — Pickaxe Duplication Fix, Reward Command Hardening & A Lighter Block Break 🛠

### Fixed: pickaxes could be duplicated ⭐

Triggering an area enchant with a delayed effect (any Animated Enchant, Drill or Cluster Bomb) and then switching hotbar slots before it finished could leave a player holding a **second copy of their pickaxe**, or destroy whatever item was in the slot they switched to.

Pickaxes now carry a permanent identity tag, and every update — blocks mined, pickaxe XP, enchant levels, prestige, quality tiers, skins — is written back only to the slot that still holds that exact pickaxe. If the pickaxe was moved away, stashed or dropped in the meantime, the update is dropped instead of being written somewhere it does not belong. No duplicate can be created.

Fixed in the core, so **your addons need no update**.

Alongside it:

- **Area enchants no longer lose the blocks and XP they earned.** A Drill or Cluster Bomb proc had its progress overwritten by the block break that triggered it; those gains now count.
- **The enchant menu stops closing on its own.** It used to shut the moment an enchant proc or Auto Miner tick rewrote the pickaxe. It now stays open, and each purchase is applied to the pickaxe as it is right now — no more silently lost purchases.
- **Buying is charged only when the upgrade lands.** If the pickaxe cannot be found, the purchase is cancelled instead of taking the currency.
- **Pickaxe XP granted by other plugins/addons now applies** instead of being silently discarded.
- **Duplicate detection** — if a player carries two pickaxes with the same identity (from the old bug), the console logs one warning naming the player and the slots. Nothing is ever deleted for you.

### Fixed: reward commands and forgiving configs 🛠

- **Empty reward commands no longer spam your console** — a blank line in any reward command list (prestige, rank, rebirth, pickaxe level, pickaxe quality, block rewards, lucky blocks, Auto Miner region commands, Battle Pass / Quests / Daily Rewards) used to crash the server's command dispatcher with an `ArrayIndexOutOfBoundsException`. Blank entries are now simply skipped.
- **Commands may be written with or without a leading `/`** — `/money give %player% 100` and `money give %player% 100` both work everywhere reward commands are configured.
- **A trailing comma in an enchant JSON list no longer breaks the enchant.** `["a", "b",]` used to smuggle an empty entry into the list, which crashed enchants such as Key Finder with a `NullPointerException` on roughly every fourth proc. Those entries are now dropped, and the console names the enchant file to tidy up.
- **Key Finder / Keyalls no longer error when they have no commands** — a missing or empty `commands` list logs a clear warning naming the enchant instead of throwing on every trigger.
- **Fortune blacklists survive a typo** — an unknown material in `fortune.json` is skipped instead of stopping the enchant from loading.

### Performance: a lighter block break ⚡

Mining is the hot path on a busy server, so this release removes work that was being repeated for every single block:

- **The pickaxe is read once per break, not four times.** Enchants, pickaxe levels, Fortune and Pickaxe Quality now share one read of the pickaxe instead of each decoding its NBT again.
- **Pickaxe lore costs nothing on skipped updates.** The lore-update interval is now checked *before* the item is decoded rather than after, and it counts blocks since the last update — so a big area-enchant proc can no longer step over the interval and leave the lore frozen.
- **Enchant formulas are compiled once** instead of being re-parsed on every proc and on every level of a buy-max. This also fixes a rare wrong-price bug when two players used buy-max at the same moment.
- **WorldGuard region checks are cheaper** — the enchant-region flag is resolved directly instead of building and scanning a flag table for every region, for every block.
- **The pickaxe-XP event is only fired when a plugin is actually listening for it.**
- **Removed a global lock** in the enchant manager that made every miner queue behind every other one.
- Supported-pickaxe checks now use a constant-time lookup.

None of this is configurable and nothing changes for players — the same numbers, less work per block.

**No configuration changes.** Update the jar and restart.

---

## 2026.3.1.0 — Pickaxe Quality, Complete Admin Menus & A Leaner Blocks Module ⭐

A new permanent pickaxe upgrade, admin menus that finally list every module, and the removal of the
weekly blocks leaderboard.

### New module: Pickaxe Quality ⭐

A permanent, buyable upgrade that lives on the pickaxe itself. Every pickaxe starts at **Tier 0** with no bonus at all; each tier a player buys permanently multiplies what that pickaxe earns while mining.

- **Multiplies what you mine** — mining currency (block rewards, sell enchants, AutoSell, Auto Miner), pickaxe experience, and Battle Pass XP. Each of the three can be switched on or off independently. Quest progress and shared payouts (currency an enchant pays out to *everyone else* online) are deliberately left alone.
- **Stacks with what you already have** — quality multiplies on top of Pickaxe Skins and the Multipliers module, so a Tier 10 pickaxe with a skin and an active global multiplier compounds all three.
- **Priced however you like** — every tier declares its own currency and price from `currencies.yml`. Prices are read as text, so OP-scale numbers such as `'2.5E30'` stay exact.
- **Ten tiers out of the box** — generated from a single cost/multiplier formula (Tier 1 = 1.1x, Tier 10 = 2x). Override any individual tier by hand for a custom price, currency, permission, required pickaxe level or reward commands, or define every tier yourself.
- **Fully configurable menu** — new `pickaxe-quality.yml` controls the whole GUI: title, size, decorations, the info item, "buy 1" and "buy MAX" buttons, the maxed indicator and the back button.
- **Two ways in** — a new **Pickaxe Quality** button in the pickaxe menu (slot 3, configurable) and the `/pickaxequality` command (`/pquality`, `/pq`).
- **Show it off** — new placeholders `%xprison_pickaxe_quality%`, `%xprison_pickaxe_quality_name%`, `%xprison_pickaxe_quality_max%` and `%xprison_pickaxe_quality_multiplier_<currency>%`, plus `%PickaxeQuality%` / `%PickaxeQualityName%` for the pickaxe lore.
- **Admins** — `/pickaxequality set <player> <tier>` (`xprison.pickaxequality.admin`).
- **Addon developers** — new `XPrisonPickaxeQualityAPI` and a cancellable `PlayerPickaxeQualityUpgradeEvent` that also lets you discount an upgrade.
- **Admin menus** — the Module Manager and the Help menu now list **every** module, Pickaxe Quality included. **Blocks** and **Mining Stats** had never appeared in either menu, so they could not be reloaded or toggled from the GUI at all and had no help page; both are now there. The two menus were rebuilt on a shared 7x3 grid, grouped by what each module does (economy and progression, the mining loop, then everything built on top), so a module sits in the same place in both.

Nothing changes for existing pickaxes until a player buys their first tier, and the module can be switched off entirely with `pickaxe_quality: false` in `config.yml`.

Both setup bundles (Casual Prison and OP Prison) ship with the module enabled and tuned to their own economies.

### Removed: weekly blocks leaderboard 🧹

The weekly blocks leaderboard has been removed. Only the all-time blocks statistic and leaderboard remain.

**What is gone**
- The `/blockstopweekly` (`/blockstopw`) and `/blockstopweeklyreset` commands.
- The `%xprison_blocks_weekly%`, `_weekly_1`, `_weekly_2` and `_weekly_3` placeholders. **If you use any of these on a scoreboard or hologram, remove them** — they no longer resolve.
- The `next-reset-weekly` and `blocks-top-weekly-format` options in `blocks.yml`. Leaving them in your file is harmless; they are simply ignored.

**Your data is safe.** The `UltraPrison_BlocksBrokenWeekly` database table is left exactly as it is — nothing is dropped or deleted. The plugin just stops reading and writing it, and never creates it on new installs. If you want the table gone, drop it yourself once you are happy with the update.

All-time block counts, `/blocks`, `/blockstop`, `/blocksadmin`, block rewards and lucky blocks are unaffected.

### Season reset now works with disabled modules 🔁

#### Fixed

- **Resetting player data no longer fails when a module is turned off.** Wiping player data
  from the main menu (either "reset all" or a single module) crashed with an error the moment
  it reached a module you had disabled in `config.yml` — and everything after it in the list
  was skipped, so a season reset silently left data behind.
- **Disabled modules are now wiped too.** Data belonging to a module you have turned off is
  cleared along with everything else, so re-enabling Ranks, Gangs, Quests or any other module
  after a season reset no longer brings the old season's progress back with it.
- A module that stores no player data now says so instead of reporting a reset it never did.

### Setup Configurations — Casual Prison & OP Prison refresh 📦

Both ready-to-use setups (and the matching bundles for X-PrisonMines, XPrisonRobots and
XPrisonArmors) have been brought fully up to date with 2026.3.0.4. **Re-download the zips** —
several of these fixes change what your players actually earn.

#### Fixed

- **Quests are no longer duplicated on OP Prison.** The OP bundle's quests were named
  differently from the ones the plugin ships, so servers ended up running *both* — the OP
  quests *and* fourteen default quests paying casual-sized rewards. The OP quest pool is now
  exactly the twelve quests it is meant to be.
- **Missing entries no longer pull in unbalanced defaults.** Anything a bundle left out —
  Casual's Auto Miner tiers 4–5, Casual's Large and Mega bombs, four quests, the Rebirth 0
  and Prestige 0 entries, an Auto Miner region — was silently filled in from the plugin's
  own defaults, at default prices. Every one of these is now defined with the numbers that
  bundle was balanced around.
- **Nuke no longer clears the whole mine.** It pays out exactly as before, but skips the
  full-region scan that was the enchant's main performance cost.
- **Removed two dead config files** (`tokens.yml`, `gems.yml`) and a dead `item-migrator`
  block that no longer do anything.

#### Added

- **Complete, editable configs.** Every menu the plugin has is now written out in the
  bundles and styled to match: the Ranks, Prestiges, Rebirths, Gangs, Enchant Upgrade and
  Disenchant GUIs, plus the rank-up / prestige / rebirth titles and sounds. Previously these
  worked but were invisible in your config files, so there was nothing to edit.
- **Private mine performance options.** The X-PrisonMines bundles now include the packet
  (virtual) mine settings and the Q-to-reset hotkey. OP Prison ships with packet mines and
  instant-break **on**; Casual Prison ships with them off.
- Soulbound-pickaxe and enchant-toggle messages, the AutoSell "nothing to sell" message and
  earnings action-bar options, and the hologram-without-DecentHolograms warning.

#### Changed

- Every remaining `&`-style colour code in the bundles is now MiniMessage, matching the rest
  of the configs.
- Casual Prison ships five bomb tiers (up to 11x11) instead of three; OP Prison is unchanged
  at six (up to 25x25).

---

## 2026.3.0.5 — MAX Badges, Locked Enchants & A Tidier Pickaxe Menu ⛏️

A pass over how enchants *read* — on the pickaxe itself and in the enchant menu. Maxed enchants stop
showing a meaningless big number, enchants a player switched off are obvious at a glance, and enchants
they have not unlocked yet stay a mystery instead of spoiling what is coming.

### For players

- **Maxed enchants show `MAX`.** Once an enchant reaches its maximum level, its line in the pickaxe lore
  shows a gold **MAX** badge instead of the raw number — no more squinting at `Fortune 10000` to work out
  whether it is finished.
- **Enchants you switched off look switched off.** An enchant you have personally toggled off is now
  struck through and greyed out with a red **[OFF]** tag, so a glance at your pickaxe tells you exactly
  what is running. An enchant that is both maxed *and* switched off keeps its badge — `Explosive MAX [OFF]`.
- **Locked enchants stay a mystery.** Enchants your pickaxe is not yet high enough level for appear as a
  **`??? Locked Enchant`** icon that only tells you the pickaxe level you need, instead of revealing the
  enchant. Clicking it reminds you of the requirement rather than opening a menu you cannot use.
- **The enchant menu reads in order.** Enchants are laid out left to right by the pickaxe level they unlock
  at, so the menu follows your progression instead of jumping around.

### For server owners

- New **`Pickaxe.max-level-format`** in `enchants.yml` — the badge shown in place of the level once an
  enchant is maxed (raw MiniMessage, gold gradient by default). Use `%Level%` inside it to keep the number
  too, e.g. `<gold>MAX</gold> <gray>(%Level%)`. Leave it empty (`''`) to always show the plain level.
- New **`Pickaxe.disabled-format`** — how a toggled-off enchant is rendered. Unlike the badge above this
  replaces the **whole** enchant line, so you can grey out the name as well. Placeholders: `%Enchant%` and
  `%Level%` (which becomes the MAX badge once the enchant is maxed). Leave it empty (`''`) to render
  toggled-off enchants exactly like active ones.
- New **`enchant_menu.locked_item`** — the placeholder icon shown in place of an enchant the player's
  pickaxe level has not reached. Fully configurable (material, name, lore, model data, glow) with
  `%enchant%` and `%required_pickaxe_level%` placeholders, and supports custom items from ItemsAdder,
  Nexo and Oraxen like any other configured icon. Set `enabled: false` to always show the real enchant.
- **Both setup bundles re-ordered.** In Casual Prison and OP Prison the enchant slots now run left to right
  by required pickaxe level. Positions are still just each enchant's `gui.slot`, so you can rearrange them
  however you like — **re-download the setup zips** to pick up the new layout.
- All three options are added to your existing `enchants.yml` automatically on the next start, with their
  comments, and default to the behaviour above.

See [enchants.yml](enchants.yml) and [Enchants](Enchants) for the full reference.

---

## 2026.3.0.4 — One Area-Enchant Engine & Configs That Update Themselves ⛏️

Area enchants (the ones that break many blocks at once) now all run through a single, shared engine —
in the core plugin *and* in every add-on. Same rewards, same statistics, same mine-reset behaviour,
no matter which enchant broke the blocks. Alongside it, config files finally update themselves
properly when a new version adds options.

### For players

- **Mine resets stay accurate.** Every area enchant announces the blocks it breaks the same way, so
  mine plugins — including PrivateMines, in both normal and packet mode — count them toward the reset
  percentage correctly.
- **Nothing stops counting.** Blocks broken, lucky blocks, quests, Battle Pass progress and pickaxe XP
  all keep working exactly as before, with no double counting.
- **Big enchants are lighter on the server.** On packet mines, an enchant that clears the whole mine is
  now resolved in one bulk step instead of block-by-block, so huge procs no longer cause a lag spike.

### For server owners

- New optional per-enchant setting **`eventStrategy`**: `PER_BLOCK` (default — most compatible, every
  other plugin sees each block), `AGGREGATE` (cheapest that still counts internally) or `NONE` (fastest,
  fully silent). Your existing `useEvents: true/false` values keep working and are mapped automatically,
  so **no configuration changes are required**.
- New optional per-enchant setting **`maxBlocks`** — a safety cap on how many blocks one proc may break.
  Defaults to `0`, meaning no cap (unchanged behaviour).
- **`removeBlocks` now works on every area enchant**, not just Nuke. Set it to `false` to make an enchant
  **reward-only**: it pays the player for the blocks but destroys nothing, changes no block state and
  sends no update packets — the cheapest way to run an area enchant. Defaults to `true`, so every
  existing enchant keeps clearing exactly as before.
- Reward-only enchants are automatically silent (`eventStrategy: NONE`) and do **not** advance the mine's
  reset percentage — nothing was broken, so nothing is reported as broken. This stops a mine from
  resetting while it is still full.
- **Much faster whole-mine enchants on packet mines.** A mine-wide enchant is now answered from the mine's
  running block census instead of scanning every position, so its cost no longer depends on mine size —
  a reward-only Nuke went from ~10 ms per proc to ~0.002 ms.

See [Shared area-enchant settings](Enchants#shared-area-enchant-settings) for the full reference.

### Config auto-updater

- **New options now actually appear in your config files.** Until now, a new setting added *inside*
  a section you already had — a new message, a new GUI item, a new module toggle — was applied
  invisibly and never written to the file, so there was nothing to find or edit. Every new option
  is now written into your file on the next start, in the same position and with the same
  explanatory comments as a freshly generated config. Options that used to be tacked onto the end
  of the file as a bare, comment-free block are placed properly too.
- **Your settings are never touched.** Values you changed, entries you added (extra ranks, custom
  mines, your own block prices) and comments you wrote are all preserved. A server that is already
  up to date has its files left byte-for-byte alone.
- **Options that changed shape are carried over.** When a simple on/off setting later grew
  sub-options (for example `auto-smelt: false` becoming `auto-smelt:` with `enabled` and `map`),
  your on/off choice is moved onto the new `enabled` flag instead of being reset.
- **The console tells you what changed.** Each file reports how many new options it gained and
  which ones, so you can see the update happen.
- **`/xprison reload` now really reloads config.yml.** Edits to `prefix`, `debug-mode`,
  `supported-pickaxes` and the number format were being ignored until a full restart.
- **`/xprison healthcheck` no longer reports false module mismatches** for modules added in a
  newer version than your config file.
- Config files whose names contain a dot (a mine an admin called `mine.1`, for example) are no
  longer split into nested sections when the file is rewritten.
- The console no longer logs a "could not save, file already exists" warning for every config on
  every startup.

> **Comments are preserved on Minecraft 1.18.1+.** On older servers, where the YAML library cannot
> round-trip comments, the merge still happens in memory — your configs are simply not rewritten,
> exactly as before.

### For developers

- New public **`AreaBreakEnchant`** base class in the API: extend it, implement `selectTargets(...)`,
  and drops, auto-sell, Fortune, prestige, currency payout, mine accounting and packet-mine support
  are all handled for you — see
  [Area Enchants: AreaBreakEnchant](Creating-Custom-Enchants#area-enchants-areabreakenchant).
- New `XPrisonBulkBlockBreakEvent` for breaks too large to enumerate block-by-block (a whole packet
  mine), carrying block type → count.
- New API helpers for hand-rolled break pipelines: `getEnchantRegionBounds`, `handleBlockBreak`,
  `handleBulkBlockBreak`, `getSellPriceForBlockExact`, `addBlocksAndExp`, `getItemFortuneLevel` and a
  `BigDecimal`-returning `addBalance` that reports what was *actually* credited after any balance cap.
  All are `default` methods, so an addon built against 1.9 still loads on an older core.
- Fixed a long-standing bug in the API's `JsonUtils`: `getOptionalInt` / `getOptionalDouble` /
  `getOptionalBoolean` rejected plain JSON numbers and booleans and silently returned the default.

### Setup bundles

The Casual Prison and OP Prison bundles (and the matching X-PrisonMines, XPrisonRobots and
XPrisonArmors bundles) have been brought fully up to date — **re-download the zips**, several fixes
change what your players earn:

- **OP Prison was running 26 quests instead of 12.** Its quests were named differently from the ones
  the plugin ships, so servers ran *both* — the OP quests and fourteen defaults paying casual-sized
  rewards.
- **Missing entries no longer pull in unbalanced defaults.** Anything a bundle left out (Casual's
  Auto Miner tiers 4–5 and Large/Mega bombs, four quests, Rebirth 0, Prestige 0, an Auto Miner
  region) was silently filled in at default prices. Every one is now defined with the numbers that
  bundle was balanced around.
- **~450 previously invisible GUI, sound and title keys** are now written out and editable (Ranks,
  Prestiges, Rebirths, Gangs, Enchant Upgrade and Disenchant menus).
- Removed two dead config files (`tokens.yml`, `gems.yml`) and a dead `item-migrator` block.
- Every remaining `&`-style colour code is now MiniMessage.

---

## 2026.3.0.3 — Exact Payouts, Add-on Enchant Fixes & Stability 💰

A precision-and-stability release: every mining payout is now exact to the last unit, two add-on
enchants that were breaking blocks for free are fixed, and a handful of rare edge cases that could
crash or stall a busy server are closed.

### Exact payouts, everywhere (OP-scale)

- **Multiplier payouts are now exact.** Stacked sell / rank / global multipliers were combined with
  floating-point math, which could leave a tiny tail on the deposit (e.g. a ×1.5 ×1.2 ×1.1 stack
  landed on `1.9800000000000002` instead of `1.98`). They are now combined with exact decimal math,
  so what a player earns matches the numbers exactly — at any balance size, including OP-scale.
- **Prestige-enchant area payouts are exact too.** The per-prestige bonus on area enchants (Nuke,
  Layer, …) is applied with exact decimal math, removing the same rounding tail.
- **Every area/AoE enchant banks earnings with full precision.** The built-in enchants (Explosive,
  Layer, Nuke, Laser Beam) already did; now the add-ons match them. Below ~9 quadrillion there's no
  visible difference; above it, players are no longer short-changed (or over-paid) by rounding.

### Drill & Cluster Bomb add-ons now pay out

Both add-on enchants were breaking blocks **for free** — the blocks simply vanished, with no sale, no
drops, and no effect on mine resets. Fixed using the same lightweight path the built-in area enchants
use, so there is **no performance cost**.

- Blocks they break are now **sold** (with auto-sell on) or **dropped to your inventory** (with it
  off), Fortune and prestige bonus included.
- They now **count toward mine-reset percentages**, on both normal mines and packet-based
  PrivateMines.
- Both send a **"you earned X" message** after the break. New config keys `earningsMessage` and
  `currencyToGive` control it; the old `message` still fires on trigger if you want both.
- **Drill, Cluster Bomb and the Animated Enchants packs 1 & 2** require X-Prison 2026.3.0.3 (Animated
  Enchants packs → 1.0.3; reward amounts otherwise identical).

### Stability

- **Fixed a rare crash on "mining for others" payouts.** Some enchant/gang payouts that credit an
  offline player could throw an error due to an operator-precedence bug; the guard now always runs
  before the online-only step.
- **Removed a potential server hang.** Buying or refunding enchant levels with the *Max* button ran
  the balance change off the main thread while briefly holding a lock the main thread also needs —
  under load that could stall. Those balance changes now run on the main thread.
- **Login no longer races an earn.** A currency load arriving at the same instant as a payout could,
  in a very narrow window, overwrite the freshly earned amount. The load never clobbers a newer
  balance now, and the active-multiplier lists are safe to read while a login is loading.

### For add-on developers

- The **enchant prestige tier** is now exposed through the API, so add-on enchants can read and apply
  it consistently with the core.

---

## 2026.3.0.2 — Broader Server Support: Spigot, Paper & Everything Else 🧩

X-Prison used to bundle its own copy of the **Adventure** text library inside the plugin jar. On Paper
that meant two copies of the same library running on the server at once — yours and the one Paper
already ships — which is a known source of hard-to-diagnose breakage whenever the two drift apart.

That copy is gone. X-Prison now uses whatever the server already provides, and works properly on
servers that provide nothing at all.

### What this means for you 🎨

- **On Paper and Folia — nothing changes.** X-Prison uses the server's own Adventure library.
  Gradients, hover text, clickable links and all your MiniMessage configs render exactly as before.
- **On Spigot and CraftBukkit — X-Prison now works out of the box.** Your MiniMessage configs are
  rendered down to classic colour codes automatically. Colours, gradients, bold, italics and hex all
  still display; only hover and click text cannot be shown, because Spigot has no way to send them.
  **You do not need to edit a single config file.**
- **On Minecraft 1.15 and older**, where the client has no hex colour support, gradients fall back to
  the nearest classic colours instead of showing raw codes.
- **A clear message at startup.** If your server cannot provide the full experience, X-Prison says so
  once in the console, explains exactly what is affected, and points you at Paper.
- **`use-minimessage: false` still works**, and now applies to the whole startup — including the
  banner — instead of taking effect halfway through. You only need it if a proxy or client-side mod
  mangles the modern chat format.
- **The plugin jar is roughly 1.5 MB smaller.**

> Every message in the default configs was checked line by line: all **968** of them render
> identically on Paper and on Spigot.

### ⚠️ Upgrade note for Spigot servers

This only affects **Spigot/CraftBukkit** — Paper and Folia servers are unaffected.

Because X-Prison used to bundle Adventure, *other* plugins on the same server could quietly borrow it
from X-Prison. Spigot allows one plugin to load another plugin's classes, so some plugins have been
running on Spigot only because X-Prison happened to supply Adventure for them.

Now that X-Prison no longer ships it, those plugins will fail to enable on Spigot with an error
mentioning `net.kyori`. **X-Prison itself is fine** — every module still loads.

If you hit this:

- **Run Paper instead of Spigot.** This is the recommended fix and resolves it for every plugin at
  once. Paper bundles Adventure for all plugins, which is what the affected plugins were relying on.
- Or ask the author of the affected plugin to bundle Adventure itself, rather than depending on
  another plugin to provide it.

When an X-Prison **addon** is affected, X-Prison now names it directly in the console instead of
printing a bare error:

```
Addon 'Example Addon' needs the Adventure library, which this server does not provide.
Run the server on Paper, or ask the addon author to rebuild it without Adventure.
```

### Fixes that came with it 🔧

- **Gang names** written with MiniMessage are now measured and matched by the text players actually
  see. Previously the formatting tags counted toward the gang name length limit and broke `/gang`
  name lookups.
- **Auto Miner action bar messages** ("Auto Miner enabled", "no pickaxe", …) were showing raw colour
  codes instead of being coloured. They now render like every other message.
- **Colour codes no longer leak** between a message and the values inserted into it, so a player or
  gang name can no longer recolour the rest of a broadcast.
- **`&k` (obfuscated)** and bare **`#RRGGBB`** hex codes now work everywhere, instead of only in some
  places.
- **Pickaxe lore** renders correctly whether or not `use-minimessage` was changed since startup, and
  its cache is now safe when the Auto Miner refreshes lore in the background.
- **`/xprison reload`** now picks up a changed `use-minimessage` setting immediately, instead of
  requiring a full restart.

### For addon developers 🧑‍💻

X-Prison no longer ships Adventure, so an addon that imports `net.kyori` directly will run on Paper
but fail to load on Spigot — and nothing warns you at compile time, because Paper's API pulls
Adventure in transitively. Addons remain unaffected on Paper.

`X-PrisonAPI` now ships a String-in/String-out text API so your addon can render MiniMessage through
X-Prison and stay portable across both, without ever touching Adventure:

```java
XPrisonTextAPI text = XPrisonAPI.getInstance().getTextApi();

text.sendMessage(player, "<gradient:#FFD700:#FFAA00>Well mined!</gradient>");
text.sendActionBar(player, "<green>+100 tokens");

String forHologram = text.toLegacySection(configLine);   // legacy section codes
String plain       = text.stripTags(gangName);           // no tags, for length checks
if (text.isRich()) { /* hover and click are available */ }
```

Pass raw config text — MiniMessage tags and/or legacy `&` codes — and X-Prison renders it correctly
for whichever server it is running on. Do not pre-render it yourself; rendering twice is how
player-supplied values end up recolouring the text around them. Every method is thread-safe and never
throws on malformed input.

---

## 2026.3.0.1 — Area-Enchant Performance & Packet-Mine Polish ⚡

The stability pass on top of 2026.3.0.0. Area enchants were the biggest remaining TPS cost on large
mines — Nuke in particular scanned the entire region block-by-block on every proc. This release makes
those enchants resolve whole regions in bulk, adds guardrails so a mistuned config can no longer stall
the server, and tightens packet-mine behaviour so packet mode and normal mode behave identically.

### Nuke — bulk region handling, and off by default 💣

- **Nuke no longer scans the mine block-by-block.** On a packet (virtual) mine it resolves the whole
  region from the mine's in-memory store in a single call — no per-block world lookups, no per-block
  events. On a large mine this replaces well over a hundred thousand block lookups per proc.
- **`removeBlocks` now means what it says, and defaults to `false`.** With `removeBlocks: false` Nuke
  pays out on the whole region but leaves the blocks in place — a "sell the entire mine without
  resetting it" enchant, and much cheaper on tick time. Previously turning it off made Nuke skip the
  region entirely, so it silently did nothing.
- **Set `removeBlocks: true` in `nuke.json`** to keep the old behaviour where Nuke also clears the
  mine. That is the expensive mode, so it is now opt-in rather than the default.

### Strict packet-mode parity 🔁

- Area enchants, autosell, block counters and pickaxe exp now produce identical results whether a mine
  is a normal world mine or a packet mine. Turning packet mode off no longer changes payouts or
  progression.

### Explosive — radius safety guard 💥

- **Explosive can no longer freeze your server with a bad radius formula.** The `radius` expression
  grows linearly with enchant level, but a sphere's block count grows *cubically* — so a formula tuned
  for `maxLevel: 1000` becomes catastrophic if you raise `maxLevel` without retuning it. Explosive now
  clamps the radius to a safe ceiling and logs a one-time warning telling you to fix the formula.
- **New `maxRadius` option** in `explosive.json` (default 32, hard limit 32) — the highest radius a
  single Explosive proc may use, regardless of what the formula returns.
- **Faster procs** — the radius expression is compiled once at load instead of being re-parsed on every
  activation.

> **Tip:** if you run a high `maxLevel`, use a logarithmic radius curve so it stays bounded —
> e.g. `"radius": "2 + (log10(level) * 2.5)"` reaches radius 12 at level 10000.

### Mining HUD — accurate blocks-per-second 📊

- **The live blocks/sec reading no longer dips toward zero every second.** It previously included the
  second currently being filled, so the number sagged at each second boundary and under-read
  mid-second — worst with instant-break and area enchants, where a whole tick's breaks land at once.
  It now averages only completed seconds.

### AutoSell — exact per-block pricing 💰

- Block sell prices are resolved with exact decimal arithmetic internally, keeping payouts precise on
  OP-scale economies where the numbers exceed what a floating-point value can represent.

---

## 2026.3.0.0 — Packet (Virtual) Block Support 📡

X-Prison now understands **virtual, packet-based mine blocks** — blocks that exist only on players'
clients and in an in-memory store, never in the server world. When a packet-mines plugin
(X-PrivateMines' packet mode) is installed, the **entire mining pipeline** — autosell with visitor
tax, pickaxe exp and block counters, all area enchants (Explosive, Layer, Nuke, Laser Beam), bombs,
quests, lucky blocks and fortune — works on virtual blocks exactly as it does on real ones.

- **Virtual-blocks API** — a new `dev.drawethree.xprison.api.virtualblocks` package lets a
  packet-mines plugin register a provider; the core resolves and removes virtual blocks through it.
  Addon enchant authors can support packet mines via `VirtualBlockProviders` — see
  [Creating Custom Enchants](Creating-Custom-Enchants#supporting-packet-based-virtual-mines).
- **`EffectiveBlocks` helper** — resolves a block's effective type (real, else virtual) and routes
  removal to the provider, so every mining feature is virtual-aware.
- **Zero behavior change when no packet-mines plugin is installed** — every new code path is gated
  behind a fast no-op, so existing servers are unaffected.

### Performance

- **Nuke now defaults to `removeBlocks: false`.** Clearing an entire mine every proc is inherently
  TPS-heavy (it touches every block in the region), so by default Nuke no longer breaks the mine —
  it simply does nothing extra beyond the block you mined, at **zero cost** (the whole-region scan
  is skipped entirely). Set `removeBlocks: true` in `nuke.json` to restore the full instant
  mine-clear; expect a TPS cost on large mines, and consider `useEvents: false` alongside it.
- **Area enchants clear virtual (packet-mine) blocks in one batched call** instead of one call per
  block, and (with packet mines) the private-mine lookup per break is now O(1) — both reduce the
  main-thread cost of area enchants at high player counts.

---

## 2026.2.9.0 — Pickaxe XP System ⛏️✨

Pickaxe Levels has been reworked from a raw blocks-broken counter into a proper **experience
system**. By default nothing changes — 1 broken block still equals 1 XP and every existing pickaxe
keeps its exact level and progress — but you can now tune how pickaxes level up in ways that
weren't possible before.

- **Pickaxe XP** — pickaxes level up by gaining experience; blocks-broken remains as a pure
  statistic (`%Blocks%` lore placeholder unchanged).
- **Per-block XP values** — award more XP for valuable blocks via the new `exp-per-block` section.
  Works with vanilla materials **and** custom blocks (ItemsAdder `namespace:id`, Nexo `nexo:id`,
  Oraxen `oraxen:id`).
- **XP source multipliers** — the new `exp-sources` section controls how fast each mining source
  levels pickaxes (`manual`, `area-enchants`, `autominer`, `api`) — e.g. halve AFK autominer
  progression.
- **Formula level curves** — generate 100+ levels from a single formula
  (`levels-formula.formula: '1000 * (level - 1)^1.5'`); explicit `levels` entries still override
  display names / rewards for milestone levels.
- **New placeholders** — lore: `%Exp%` / `%Exp_Required%`; PAPI: `%xprison_pickaxe_exp%`,
  `%xprison_pickaxe_exp_required%`.
- **Addon API** — new cancellable `PlayerPickaxeExpGainEvent`, extensible `PickaxeExpSource`
  registry, and `getPickaxeExp` / `addPickaxeExp` / `setPickaxeExp` methods.
- **Fully backwards compatible** — `blocks_required` configs keep working (read as XP required),
  existing pickaxes auto-migrate on first hold (XP seeded from blocks-broken), and levels are
  never taken away.

---

## 2026.2.8.2 — Oraxen Custom-Block Support 🧱

X-Prison now works with **[Oraxen](https://oraxen.com)** custom items and blocks too — the same way it
already works with ItemsAdder and Nexo.

- **Use Oraxen blocks anywhere you use ItemsAdder/Nexo** — mine block palettes, AutoSell sell-prices
  and GUI icons all accept Oraxen blocks. Write the id with an **`oraxen:` prefix**, e.g. `oraxen:sapphire_ore`.
- **Full mining integration** — breaking an Oraxen block mines, sells and counts toward stats, and all
  pickaxe enchants, pickaxe levels and mining-stats fire on it, across every Oraxen block type
  (note-block, string-block, chorus, shaped). Mines reset with the correct Oraxen block, and
  `/oraxen reload` re-loads your mine + AutoSell data automatically.
- **Optional & safe** — Oraxen is a soft-dependency; servers without it are unaffected, and vanilla +
  ItemsAdder + Nexo + Oraxen blocks can be mixed in the same mine.

---

## 2026.2.8.1 — Nexo Custom-Block Support 🧱

X-Prison now works with **[Nexo](https://nexomc.com)** custom items and blocks, exactly the way it
already works with ItemsAdder.

- **Use Nexo blocks anywhere you use ItemsAdder** — mine block palettes, AutoSell sell-prices and GUI
  icons all accept Nexo blocks. Write the id with a **`nexo:` prefix**, e.g. `nexo:sapphire_ore`.
- **Full mining integration** — breaking a Nexo block mines, sells and counts toward stats, and all
  pickaxe enchants, pickaxe levels and mining-stats fire on it. Mines reset with the correct Nexo
  block, and `/nexo reload` re-loads your mine + AutoSell data automatically.
- **Optional & safe** — Nexo is a soft-dependency; servers without it are unaffected, and vanilla +
  ItemsAdder + Nexo blocks can be mixed in the same mine.

---

## 2026.2.8.0 — OP-Scale Commands, Exact AutoSell & Quality-of-Life 🛠️

A follow-up to the big-number economy that fixes the remaining spots where large numbers were still
capped or imprecise, plus a few admin conveniences.

### Currency commands

- **Withdraw any amount.** `/<currency> withdraw` no longer caps at ~2.1 billion — it accepts the full
  OP-scale range, and the physical note stores the exact amount, so a withdrawn note redeems back to
  precisely what you put in (even in the sextillions and beyond). Older notes still redeem fine.
- **Type suffixes anywhere.** Every currency amount command — `give`, `withdraw`, `pay`, `set`,
  `remove` — now understands short suffixes like `10Q`, `10S`, `10QT`, and `1.5k` (as well as plain
  numbers, commas, and scientific `1E48`). No more pasting 25-digit numbers.

### AutoSell

- **Exact sell payouts.** The entire sell pipeline (`/sellall`, auto-sell, sell regions) now calculates
  with arbitrary precision, so selling huge quantities at high prices credits the exact total with no
  rounding drift. Sell prices in `autosell.yml` can also be written with suffixes / scientific notation.

### Number formatting

- **Configurable suffixes.** The large-number suffixes (`k`, `M`, `B`, `T`, `q`, `Q`, `QT`, `S`, …) are
  now defined in `config.yml` under `number-format.suffixes`, so you can rename or extend the tiers.
  These same suffixes are what commands parse, keeping input and display in sync. Note they are
  case-sensitive: `q` = 10¹⁵, `Q` = 10¹⁸.

### Pickaxe Levels

- **Set a pickaxe's level directly.** New admin command `/pickaxelevel set <player> <level>`
  (alias `/pxlevel`, permission `xprison.pickaxelevels.admin`) sets the level on a player's pickaxe and
  aligns its progress so the level bar reads correctly.

### Prestige

- **No more auto-prestige spam.** With auto-prestige enabled, the "Started /maxprestige…" message no
  longer repeats every cycle — it now shows only when a player runs `/maxprestige` themselves.

> Developer note (breaking): `XPrisonAutoSellEvent` and `XPrisonSellAllEvent` now expose
> `Map<AutoSellItemStack, BigDecimal>` (was `Double`) for exact prices — recompile add-ons that listen
> to these events.

---

## 2026.2.7.3 — Big-Number (OP-Scale) Economy 💰

OP-prison economies can now **hold, earn, and spend astronomically large amounts, exactly** — end to
end. Previously balances lost precision past ~9 quadrillion (small earnings or purchases could
silently vanish), huge numbers could break the display, and rank/prestige costs were capped even
lower. This release makes the whole economy exact at any scale.

### Currency core

- **Exact balances at any scale.** Currency is stored and calculated with arbitrary precision, so
  amounts in the sextillions/septillions (`S` and beyond) stay exact — every unit earned or spent is
  counted, with no silent rounding on huge balances.
- **Money formatting never breaks on huge numbers.** The short format (`1.5k`, `3.2M`, `7.8S`, …)
  handles any magnitude and falls back to scientific notation beyond the largest suffix instead of
  erroring on extreme values. Negative amounts keep their sign.
- **Commands read the full amount you type.** `/<currency> give/set/remove/pay` apply the exact number
  entered (e.g. `1000000000000000000000000`) instead of rounding it.
- **`/<currency> give` reports what was actually credited**, so a `max-amount` cap can't masquerade as
  a full give.
- **Exact balance displays** in `/<currency>` and the mining-HUD balance placeholder.

### Rest of the economy

- **Rank & prestige costs are no longer capped.** Costs were limited to ~9.2 quintillion — you
  couldn't even configure an `S`-scale rankup. They now accept exact huge values, and buying a
  rank/prestige deducts the exact cost (no leftover dust).
- **Rebirth currency requirements** accept exact OP-scale amounts (no longer rounded down).
- **Mining income is exact** — AutoSell and AutoMiner deposits, and the multiplier applied to every
  mined block's payout, are calculated without precision loss.

### Config

- **`max-amount` / `starting-amount`** in `currencies.yml` accept exact huge values (e.g.
  `1000000000000000000000000`) or scientific notation (`"1E48"`). The shipped default `max-amount` is
  now **effectively unlimited**, so players reach `S` and beyond out of the box — set a plain number to
  impose a cap.

> Fully backwards compatible: existing balances **migrate automatically** on first start; all add-ons
> keep working. Works on MySQL/MariaDB, SQLite and H2. *Servers upgrading from an older version:* raise
> `max-amount` in your existing `currencies.yml` to lift the old 1-quadrillion cap. Enchant amounts
> driven by config formulas remain standard-precision for now (a later update).

---

## 2026.2.7.2 — Auto Rank-up & Auto Prestige to Max ⛏️

Auto rank-up and auto prestige now advance players as far as they can afford in a single pass,
instead of a single step per interval.

### Improvements

- **Auto rank-up** now ranks a player up to the **highest rank they can currently afford** each pass
  (like `/rankup max`), so players no longer crawl up one rank at a time while sitting on plenty of
  currency.
- **Auto prestige** now takes an eligible player straight to their **highest affordable prestige**
  each pass (like `/maxprestige`), rather than one prestige per interval.

> No config changes required — existing `auto-rank-up` / `auto-prestige` settings keep working.

---

## 2026.2.7.1 — History Cleanup & Database Tuning 🧹

The **History** module used to grow your database without limit — a record was written for every
currency change, auto-mine tick and more, and nothing was ever removed automatically. This release
keeps history under control and makes `/history` faster to open.

### New

- **New `history.yml`** — tune the module without touching code:
  - `retention.max-age-days` (default **30**) — automatically removes history older than this. Set
    to `0` to keep everything forever.
  - `retention.cleanup-interval-minutes` and `retention.clean-on-startup` — control when cleanup runs.
  - `view-limit` (default **100**) — how many recent entries `/history` loads.
  - `log-events` — turn logging of individual event types on/off (disable the high-volume
    `currency-receive` / `currency-lose` / `automine` if you don't need them).

### Improvements

- **Automatic cleanup** of old history so the database no longer grows unbounded.
- **Database indexes** on the history table — `/history` and clearing a player's history are now
  much faster on large tables.
- `/history` loads only the most recent entries instead of a player's entire history at once.

> Existing servers upgrade in place. With the defaults, history older than 30 days is cleaned up on
> first startup — raise `max-age-days` (or set it to `0`) beforehand if you want to keep older records.

See the [History](https://github.com/Drawethree/X-Prison/wiki/History) page for details.

### Database — faster & safer

A broad tune-up of how X-Prison talks to your database. No gameplay or data-format changes.

- **New indexes** on the busiest tables (gang invites, currency leaderboards, history) keep menus
  and leaderboards fast as your database grows.
- **Batched bulk saves** — currency, multipliers and quests for all online players are now written
  in a single batched statement per group instead of one round trip per row (much lighter on MySQL).
- **Faster gang startup** — pending invites load in one query instead of one per gang.
- **Cleaner shutdown** — the plugin waits for in-flight saves to finish before closing the database.
- **Better MySQL compatibility** — new `mysql.use-ssl` / `mysql.timezone` options plus SSL/timezone/
  public-key handling so MySQL 8 connects cleanly.
- **Safer connection pool** — leak detection on by default (`leak_detection_threshold: 30000`),
  fewer idle connections (`minimum_idle: 2`), and a config missing `connection_properties` can no
  longer build a broken pool.
- Quieter console — the periodic auto-save no longer logs every few minutes.

> The new `leak_detection_threshold` / `minimum_idle` defaults apply only if you haven't customised
> your `connection_properties`. See [config.yml](https://github.com/Drawethree/X-Prison/wiki/config.yml).

---

## 2026.2.7.0 — Developer Events Expansion 🔌

A big expansion of the developer API: **17 new events** across almost every module, so addons and
integrations can react to — and in most cases veto — far more of what happens on your server. No
config changes and no gameplay changes; existing servers upgrade in place.

### For developers

New events (most cancellable), grouped by module:

- **Gangs** — value change, rename, invite, ownership transfer.
- **Multipliers** — global set, global reset, personal reset.
- **Enchants / soulbind** — pickaxe soulbind & unsoulbind.
- **Battle Pass** — reward claim, premium change.
- **Mines** — teleport into a mine, region redefine.
- **Auto-Sell** — toggle.
- **Bombs** — throw (before it arms), give.
- **Currency** — player-to-player pay, as one cancellable transaction with a mutable amount.

See the [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API#events) page for
the full list and each event's exposed data.

---

## 2026.2.6.7 — Enchant Performance & API ⚡

More enchant-system hardening — a lighter mining hot path, new developer events, and a consistency fix for
reward-multiplier enchants. No config changes; existing servers upgrade in place.

### Fixes

- **Reward-multiplier enchants now respect the pre-trigger event.** Currency-multiplier enchants (Token/Gem
  Merchant) now fire the same cancellable pre-trigger event as every other enchant, so booster/modifier plugins
  and the events API can adjust or cancel their procs consistently.

### Performance

- **Lighter mining hot path** — removed redundant re-parsing of pickaxe data when applying enchant effects, and
  capped the pickaxe-lore render cache so it can't grow unbounded on long-running servers.

### For developers

- **New `XPrisonEnchantDisenchantEvent`** (cancellable) fires when a player refunds enchant levels — veto a
  disenchant or adjust the refund. See the [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API#enchant-events).

---

## 2026.2.6.6 — Enchant Engine Cleanup ⚙️

Internal hardening of the enchant system with a few owner-facing wins. Existing servers need no action — new
config keys are added automatically on the next start and default to the previous behaviour.

### Fixes

- **Area enchants now respect other plugins' block protection.** With `useEvents` enabled, Explosive, Layer,
  Nuke and Laser Beam now correctly skip any block whose break was cancelled by another plugin, instead of
  breaking it anyway.

### New

- **Configurable click amounts.** How many levels each mouse click refunds (disenchant menu) or adds (admin
  `/createpickaxe` menu) is now editable in [`enchants.yml`](https://github.com/Drawethree/X-Prison/wiki/enchants.yml)
  under `disenchant_menu.click-amounts` and `enchant_menu.admin-click-amounts` — set your own numbers, or use
  `max` to refund every level at once.
- **New pickaxe & enchant placeholders** — `%xprison_pickaxe_value%` plus per-enchant `level`, `prestige`,
  `activations` and `max` placeholders. See the [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders) page.
- **More permission control.** New `xprison.enchants.toggle` and `xprison.enchants.pickaxeslot` nodes gate those
  menu features (allowed by default — deny to hide), and a new `require-enchant-use-permission` option switches
  per-enchant use permissions to positive-grant (an enchant only works if the player explicitly holds
  `xprison.enchants.use.<enchant>`).

### Under the hood

- Rebuilt the buy / refund / prestige level-change logic on one shared code path, so effect refresh (including
  the per-enchant on/off toggle) behaves identically everywhere.
- Consolidated the four area-mining enchants onto a single shared base, removing a large amount of duplicated code.

---

## 2026.2.6.5 — Enchant Toggle Fixes 🛠️

Follow-up fixes for the new per-enchant on/off toggle.

- **Disabling an enchant now removes its effect immediately.** Turning off an effect enchant such as **Speed, Haste, Night Vision, Jump Boost, Efficiency, Unbreaking or Fly** used to leave the effect stuck on the player (e.g. Speed kept its potion effect). Disabling one now correctly strips the lingering effect the moment you close the menu, and enabling it re-applies it.
- **Fly enchant is friendlier to other flight sources.** When a pickaxe is put away, the Fly enchant no longer removes flight from players in **Creative/Spectator** mode or who hold a configured **keep-flight permission** — so it won't fight with `/fly` from other plugins. Configure the permissions under the new `fly.keep-permissions` list in [`enchants.yml`](https://github.com/Drawethree/X-Prison/wiki/enchants.yml) (default: `xprison.fly.keep`).

---

## 2026.2.6.5 — Enchant Upgrade Menu ✨

Clicking an enchant in the pickaxe menu now opens a **dedicated upgrade screen** for that enchant, instead of buying levels straight from the main menu.

- **Per-enchant upgrade menu** — click any enchant to open its own screen showing its description, current level, activation chances and prestige progress, with clear buttons to buy **+1, +5, +25, +50 or MAX** levels. Each button shows exactly how many levels you'll get and the total price before you buy.
- **Personal ENABLED / DISABLED toggle** — every enchant can now be switched off just for you, right from its upgrade screen. A disabled enchant simply won't trigger while you mine — great for muting an effect you don't want without refunding it. The choice is remembered on the pickaxe.
- **Prestige in one place** — for prestige-enabled enchants, the Prestige button now lives inside the enchant's upgrade screen.
- **Clear "maxed" state** — once an enchant is fully levelled, the upgrade buttons are replaced by a configurable **MAXED** indicator.
- **Fully configurable** — the whole screen lives in a new `enchant_upgrade_menu` section of [`enchants.yml`](https://github.com/Drawethree/X-Prison/wiki/enchants.yml): title, size, info icon, every upgrade button (add / remove / re-price freely), the toggle look, the prestige and back buttons, and optional decorations. Existing servers get the new section automatically on next start.

---

## 2026.2.6.4 — Polish & Stability 🛠️

A cleanup release that hardens the newer engagement modules ([Battle Pass](https://github.com/Drawethree/X-Prison/wiki/Battle-Pass), [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests), [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards)) and the Live [Mining HUD](https://github.com/Drawethree/X-Prison/wiki/Mining-Stats) for busy production servers. **No config changes and no new settings** — existing setups upgrade in place.

- **Smoother on busy servers** — admin and player actions that touch the database (quest rerolls, Battle Pass season resets, and dashboard/admin edits to Quests / Battle Pass / Daily Rewards, including for offline players) now run off the main server thread, so they no longer risk a brief tick hitch on large servers.
- **Battle Pass memory fix** — the per-player mine-to-earn XP tracker is now cleaned up when a player leaves, so it can't slowly grow on long-running servers with lots of unique miners.
- **Sturdier Mining HUD** — a single mistyped placeholder in your `mining-hud` line can no longer blank the HUD for everyone; the bad placeholder is skipped, the rest of the HUD keeps working, and the issue is logged once.
- **Consistent multiplier display** — quest reward multipliers now render the same everywhere (menu and reward messages).
- **Cleaner mining stats** — the periodic mining summary no longer holds on to stale totals when the summary display is turned off.

---

## 2026.2.6.3 — Live Mining HUD ⛏️📊

A live, at-a-glance HUD for miners, plus a quality-of-life win for pickaxes.

### Live Mining HUD

The [Mining Stats](https://github.com/Drawethree/X-Prison/wiki/Mining-Stats) module can now show players a **live action-bar HUD** while they mine — earning rates and stats update in real time right above the hotbar, on top of the existing once-a-minute chat recap.

- **Real-time rates at a glance** — money/minute, tokens/minute, gems/minute (any currency), blocks-per-second (BPS), blocks/minute and current balances, refreshed every second while mining and fading out a few seconds after you stop.
- **Fully configurable line** — build your own HUD in the new `mining-hud` section of `mining-stats.yml` from built-in placeholders (`%money_per_min%`, `%blocks_per_sec%`, `%balance_gems%`, …) mixed freely with **any PlaceholderAPI placeholder** (`%xprison_prestige_id%`, `%vault_eco_balance%`, …). MiniMessage / `&` colours supported.
- **Tunable** — refresh rate, the rolling window used for the per-minute rates, the BPS window, and how long the HUD lingers after your last block are all adjustable.
- **Built for big servers** — the HUD only does work for players who are actually mining, so it stays light no matter how many players are online, and it costs nothing extra unless you add PlaceholderAPI placeholders.
- **The chat summary still works** — the HUD is an additional, independently toggleable display; the periodic mining chat recap is unchanged.
- Enabled out of the box in the **Casual Prison** and **OP Prison** setup bundles (which also switch off AutoSell's own earnings action bar so the two don't overlap). Off by default for existing servers — flip `mining-hud.enabled: true` to turn it on.

### Choose your pickaxe slot ⛏️

Players can now pick which hotbar slot their pickaxe lives in — and it **stays there**.

- **New "Pickaxe Slot" button in the enchant menu** — opens a *Choose Pickaxe Slot* screen. The slot your pickaxe is currently in is highlighted; click any other slot to instantly move your pickaxe there.
- **It's remembered** — your choice is saved to the pickaxe itself and the pickaxe is automatically moved back into that slot when you **log in, respawn, or pick it up**, so it never drifts around your hotbar again.
- **Fully configurable** — the new `enchant_menu.pickaxe_slot_item` button and the new `pickaxe_slot_menu` section (title, size, slot layout, and the selected / available / back / pickaxe-preview items) are all editable in `enchants.yml`. Existing servers get the new keys automatically on next start.
- Applied to the default config and both the **Casual Prison** and **OP Prison** setup bundles.

---

## 2026.2.6.2 — Battle Pass "Rewards" menu glow-up 🎟️

A cleaner, more informative [Battle Pass](https://github.com/Drawethree/X-Prison/wiki/Battle-Pass) menu (`/bp`) — with a live progress bar and reward tiles that show their claim state at a glance.

- **Redesigned reward tiles** — every level shows a tidy tooltip: `Level X (Claimed / Unlocked / Locked / Premium)`, a short status description, an **Information** line with the reward **Type** (Free/Premium), and an itemised **Rewards** list built automatically from that tier's rewards. Tile name and lore now come from one shared `gui.tier-item` template, so you style every level at once (remove the block to fall back to per-tier lore).
- **State-based tile icons** — an unclaimed reward now shows a **Minecart with Chest** and a claimed reward an **empty Minecart**, so progress reads instantly. Fully optional and per-state: set `material:` under any `gui.status.<state>` entry (`claimed`, `claimable`, `locked`, `premium-locked`) to choose the icon, or omit it to keep each tier's own artwork.
- **Live progress bar** — a row of panes fills **green** as players advance and turns **red** at their current level (colours configurable under `gui.progress`).
- **Refreshed title** — the menu is now titled **Battle Pass (Rewards)**.
- Applied to the default config and both the **Casual Prison** and **OP Prison** setup bundles.

---

## 2026.2.6.1 — Engagement Polish ✨

On-screen feedback, config fixes, and **fairer quests across the rank ladder** for the [Battle Pass](https://github.com/Drawethree/X-Prison/wiki/Battle-Pass), [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests) and [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards) modules.

- **On-screen titles & sounds for big moments** — Battle Pass tier-ups, quest completions/claims, and daily-reward claims & streak milestones now pop a configurable title and play a sound, so wins *feel* like wins. Everything lives under a new `effects:` section in each module's config, with each title and sound individually toggleable (`enabled: true/false`) and fully MiniMessage styled. On by default; quest 25/50/75% milestone effects are off by default to avoid noise.
- **Config auto-update fixed** — Battle Pass, Quests and Daily Rewards configs now correctly receive new settings on update, just like every other module (previously some new keys could be missed).
- Cleaner server console and tidier internals across all three modules.

### ⚖️ Fair Quests — scaling & permission gating

Make daily/weekly quests fair across your whole rank ladder. A goal that's a grind for a fresh player and trivial for an endgame player can now scale to each player — and you can hand different ranks different quests.

- **Per-player goal scaling** — give any quest a formula and its target grows with the player's progression. e.g. `target-formula: "target * (1 + 0.25 * scale)"` makes "mine 2,500 blocks" become 3,750 at rank 2 and 5,000 at rank 4. Turn it on with `scaling.enabled: true` in `quests.yml`.
- **Pick what "scale" means** — `scaling.source` can be `RANK`, `PRESTIGE`, `REBIRTH`, or `PERMISSION` (where each rank/group carries a weight node). Default is `RANK`.
- **Reward scaling** — quests expose a `%multiplier%` (the player's reward factor) and a scaled `%target%` to their reward commands/messages, so bigger goals can pay out bigger and the menu shows each player their real numbers.
- **Stable for the period** — a quest's difficulty is locked in when it's assigned, so ranking up mid-day never makes your in-progress quests suddenly harder.
- **Permission-gated quests** — add `permission: "<node>"` to any quest and only players with that node will ever be assigned it. Build low-rank and high-rank quest pools that feel right for each tier.

> Both scaling and gating are **off by default** and fully optional — existing quest configs keep working exactly as before.

---

## 2026.2.6.0 — Engagement Update 🎯

Three brand-new, fully-configurable modules that give your players a reason to log in every day, goals to chase every session, and a season to climb every month. Each can be toggled on/off in `config.yml` and works on both Casual and OP setups. See the [Battle Pass](https://github.com/Drawethree/X-Prison/wiki/Battle-Pass), [Quests](https://github.com/Drawethree/X-Prison/wiki/Quests) and [Daily Rewards](https://github.com/Drawethree/X-Prison/wiki/Daily-Rewards) pages.

### ⚔️ Quests & Battle Pass extensions
- **Mine-to-earn Battle Pass XP** — players gain Battle Pass XP directly from mining, with a configurable rate and an optional daily cap (`xp-sources.mining` in `battlepass.yml`).
- **Battle Pass XP Boosters** — run timed XP events or sell personal boosts with `/bp booster global|give|clear`. Global and personal multipliers stack (up to a configurable cap) and show in the Battle Pass menu and via placeholders.
- **More quest types** — quests can now track **selling items, play time, reaching a balance, and mining a specific block** (`SELL_BLOCKS`, `PLAYTIME`, `REACH_BALANCE`, `MINE_SPECIFIC`), on top of the existing nine.
- **Quest quality-of-life** — optional **auto-claim** on completion, **category tabs** (Daily / Weekly / Permanent) in the menu, **progress action-bar** updates at 25/50/75%, and reset-countdown placeholders.
- **Reroll economy** — `/quests reroll` can cost a currency and sit behind a cooldown, with optional weekly rerolls (`reroll` in `quests.yml`).

### 🗓️ Daily Rewards (`/daily`)
- Claim one reward per day from a configurable, **unlimited** reward cycle.
- **Login streaks** that grow each consecutive day and reset if you miss one, plus **milestone bonuses** at any streak values you choose.
- Players are prompted on join when a reward is waiting. Configurable timezone & reset hour, MiniMessage styled, with a calendar GUI.

### 📜 Quests / Missions (`/quests`)
- **Daily, weekly and permanent** quests across 9 objective types (mine blocks, earn currency, rank up, prestige, rebirth, trigger enchants, use bombs, join a gang, auto-mine).
- Each player gets a randomized, weighted selection that **rotates automatically**. Live progress bars, claimable rewards, and `/quests reroll`.
- Define **unlimited** quests entirely from `quests.yml`.

### 🏆 Battle Pass (`/battlepass`, `/bp`)
- A **seasonal** track with **Free and Premium** tiers. Earn XP and climb **unlimited** tiers; premium is unlocked by permission or your store.
- XP flows in from **quests, daily rewards, prestige and rebirth**. Start a fresh season any time with `/bp newseason <id>`.
- Every tier, reward and the XP curve is configurable in `battlepass.yml`.

### 🔌 Developer API & Placeholders
- New public APIs: `getBattlePassApi()`, `getQuestsApi()`, `getDailyRewardsApi()`, each with their own events.
- New PlaceholderAPI placeholders for all three modules (see the [Placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders) page).

### 🐛 Bug Fixes
- Fixed the **Rebirths** module failing to load (`Integer cannot be cast to Double`) when a rebirth requirement's amount was written as a whole number instead of a decimal. Requirement values now accept any number format.

### ✨ Polished menus & ready-made setups
- All four engagement menus — **Battle Pass, Quests, Daily Rewards and Auto Miner** — now have a neater, framed look: themed borders, section labels (e.g. a clear **FREE** / **PREMIUM** split on the Battle Pass) and dividers. This is driven by a new optional `decorations:` block in each menu's `gui:` config, so you can add your own borders, labels and accent panes to any of these menus.
- Both ready-to-run setups (**Casual Prison** and **OP Prison**) now ship complete, economy-tuned configs for Battle Pass, Quests and Daily Rewards out of the box — a 15-tier season for Casual, a 30-tier season for OP, full daily/weekly/permanent quest pools, and 7-day reward cycles with streak milestones.
- The Auto Miner menu text is now fully MiniMessage-styled to match the rest of the plugin.

---

## 2026.2.5.0 (2026-06-27)

### Full ItemsAdder Support in Menus 🎨

X-Prison already let you use **ItemsAdder custom blocks** in mines and auto-sell — now you can use **ItemsAdder custom items** as menu icons across the whole plugin too. Anywhere a menu icon, filler, or button has a `material:` option, point it at an ItemsAdder item using its `namespace:id` (the same style you already use for custom blocks), e.g. `material: "mypack:ruby_gem"`.

This works in the **Ranks, Prestiges, Rebirths** menus, the full **Gangs** interface, the **AutoMiner** menu, the **Enchant / Disenchant** menus (per-enchant icons, currency items, help/skins/empty-slot decorations), and the **Pickaxe Skins** menu.

- If ItemsAdder isn't installed, or an id is mistyped, the icon safely falls back to a plain item with a clear console warning instead of breaking the menu.
- Vanilla material names keep working exactly as before — **no config changes are required**.
- Functional/equippable items (the physical currency item, bombs, and the first-join pickaxe) intentionally stay vanilla materials to keep gameplay logic reliable.

---

## 2026.2.4.0 (2026-06-25)

### New Ranks, Prestiges & Rebirths Menus 🪜

Three brand-new interactive menus let players browse and advance their progression without memorising commands:

- **`/ranks`** — a paginated list of every rank, clearly marked as **unlocked ✔**, **current ➤**, **next**, or **locked 🔒**, with the cost shown. Click the next rank to rank up right from the menu.
- **`/prestiges`** — the same browsable list for prestiges. In *unlimited prestige* mode it automatically switches to a clean status view (current prestige, next prestige, and a live progress bar).
- **`/rebirths`** — lists every rebirth with its requirements ticked off **green when met / red when not**, and lets eligible players rebirth with a click.
- Every part of these menus — title, size, slots, materials, names and lore — is **fully configurable** in the new `gui:` section of `ranks.yml`, `prestiges.yml` and `rebirths.yml`.

### Customizable Gangs Menus 🏰

The whole Gangs interface is now **configurable** instead of hard-coded. Under the new `gui:` section of `gangs.yml` you can restyle:

- The main **`/gang` panel** and each of its buttons (info, rename, members, invites, disband).
- The **Manage Members** and **Pending Invites** lists (titles, slots, head layout and lore).
- The **disband confirmation** screen (title, and the YES/NO item materials, names and slots).

All existing behaviour (permissions, kicking, cancelling invites, renaming) is unchanged — only the look is now in your hands.

### Pickaxe Soulbinding 🔒

Pickaxes can now be **soulbound to their owner** so they can't be stolen, lost, or accidentally given away. This is a brand-new system and it's **on by default** — tune or disable it under the new `soulbinding:` section of `enchants.yml`.

- **Auto-binds on first hold.** The first player to hold or pick up a pickaxe becomes its owner. The owner's name shows right on the pickaxe lore (new `Soulbound to:` line).
- **Others can't use it.** If someone else gets hold of a soulbound pickaxe, they can't mine with it or open its enchant menu — they just get a "soulbound to X" message.
- **Others can't pick it up.** Soulbound pickaxes on the ground can't be grabbed by other players, and with **auto-return** enabled they're sent straight back to their owner (instantly if online, or on their next login if offline).
- **`/unsoulbind`** (alias `/clearsoulbind`) — staff/players with `xprison.unsoulbind` can clear a pickaxe's owner while holding it, so it can be re-bound or traded.
- **Bypass permission** `xprison.soulbind.bypass` lets staff ignore every soulbind & inventory restriction.
- Each behavior is independently toggleable: `enabled`, `bind-on-first-hold`, `block-pickup-by-others`, `block-use-by-others`, `auto-return-to-owner`.

### Inventory Protection 🛡️

New safeguards (under `inventory-protection:` in `enchants.yml`) stop valuable enchanted pickaxes from being lost by accident:

- **No accidental drops** — dropping an enchanted/soulbound pickaxe is blocked.
- **Can't be stashed away** — storing a pickaxe in chests, ender chests, shulkers, hoppers, or item frames is blocked (covers shift-click, drag, and number-key swaps).
- **Won't despawn on the ground** — on Paper, a dropped enchanted pickaxe stays put instead of vanishing after a couple of minutes.
- **Kept on death** — enchanted pickaxes are taken out of death drops and handed back on respawn.

All protections respect the `xprison.soulbind.bypass` permission, and each can be turned off independently (`prevent-dropping`, `block-storing-in-containers`, `prevent-ground-despawn`).

---

## 2026.2.3.4 (2026-06-24)

### Performance — Smoother TPS ⚡

We chased down the lag spikes some servers saw during mine resets and when the **Nuke** enchant fires, and quieted some noisy logs.

- **Mines no longer all reset at the same time.** Previously, after a restart every mine's timer was set in the same instant, so they'd all reset together and stack up a single big TPS hit (and stay synced afterwards). Mine reset timers are now **evenly staggered** across one reset interval, ordered by mine name — with N mines they're spaced `reset-time ÷ N` apart (e.g. 26 mines on a 10‑minute timer reset ~23 seconds apart, from 10:00 to ~19:36 after startup). No mine resets sooner than its configured `reset-time` — they're just spread out evenly instead of bunched together. The stagger persists on every cycle, and no config changes are needed.
- **Faster Instant mine resets.** The Instant reset path stopped doing redundant per-block work — it no longer performs a Java reflection lookup or an "is ItemsAdder installed?" check for *every single block* in the mine. Both are now resolved once per reset. Big mines on Instant reset rebuild with a noticeably smaller TPS dip; behavior (the whole mine appearing at once) is unchanged. *(Tip: very large mines can be set to `reset-type: Gradual` to spread the rebuild over multiple ticks.)*
- **Lighter Nuke enchant.** Nuke was setting every affected block to air **twice** (once in the enchant, once in the mine handler) and triggering physics/light updates on each — across a whole mine that's a lot of wasted main-thread work. It now clears each block **once, without physics updates**, and looks up the AutoSell handler a single time instead of per block. Rewards, AutoSell, drops and mine block-counts all behave exactly as before. *(For the single biggest Nuke TPS win on servers that don't need other plugins to see each broken block, set `"useEvents": false` in `nuke.json`.)*

### Quieter Console 🔇

- **No more "Saved/Loaded currencies/multipliers of player X to DB" spam.** These per-player database messages printed constantly even with debug mode off. They're now **debug-only** — enable `debug-mode: true` in `config.yml` if you want to see them. The once-per-shutdown "Saved all … to DB" summaries still show normally.

### Mine Holograms Fixed 🪧

- **Mine holograms now survive restarts.** The floating mine holograms (timer countdown, blocks left, blocks mined) used to **freeze after every server restart** — the timer would stop counting down. Mine holograms now run on **[DecentHolograms](https://www.spigotmc.org/resources/96927/)** instead of the old built-in system, so they're rebuilt cleanly on every start and keep updating reliably.
- **Action required:** install the free **DecentHolograms** plugin to use mine holograms. It's an optional (soft) dependency — if it isn't installed, X-Prison still runs perfectly, mine holograms just won't show (you'll see one reminder in the console).
- **Your existing holograms are migrated automatically** — their positions are read from your mine files and recreated in DecentHolograms on first start; no need to recreate them. *(One-time note: any leftover floating text from the old system can be cleared with a vanilla `/kill` on stray armor stands near old hologram spots.)*
---

## 2026.2.3.3 (2026-06-19)

### Integrations 🔌

- **MVdW Placeholders support removed** — `MVdWPlaceholderAPI` is no longer required or used by X-Prison. Every X-Prison placeholder remains fully available through **PlaceholderAPI**, the recommended and actively-maintained option, so most servers are unaffected. If you were using MVdWPlaceholderAPI specifically, install PlaceholderAPI and use the same `%xprison_...%` placeholders.

---

## 2026.2.3.2 (2026-06-18)

### Quality of Life — Satisfying Feedback 🔊✨

Mining and commands now *feel* responsive, with no extra setup required:

- **Live earnings action bar** — while AutoSell is on, players now see a running **session total** of their earnings climb on the action bar as they mine (e.g. `+ $1,250 Money`), instead of mining in silence. The total keeps growing while they mine and resets to 0 once they stop for a few seconds (`reset-after-seconds`). Refreshed about once per second so chat and the action bar are never spammed. Fully configurable in `autosell.yml` under `earnings-actionbar` (toggle, message format with `%price%` / `%currency%`, refresh rate, reset delay) — and the amount uses your real currency formatting. Works on both Spigot and Paper.
- **Sound feedback on actions** — success and error sounds now play across the plugin wherever it makes sense: rankup/prestige/rebirth failures, enchant buying & refunding, prestiging an enchant, currency pay/withdraw/redeem, gang create/join/leave/invite/kick, AutoMiner tier upgrades, multipliers, AutoSell, and admin commands like `/sellall`, bomb giving, mine resets and `/xprison reload`. Players instantly *hear* whether an action worked or failed.
- **Configurable & optional** — all feedback sounds are controlled from a new `feedback` section in `config.yml` (`command-sounds: true/false`, plus customizable `success` / `error` / `info` sounds). Set `command-sounds: false` to silence them entirely; everything respects your existing MiniMessage and PlaceholderAPI setup.

### AutoSell Fixes 🛠️

- **Region prices now fall back to global** — if a player mines inside a configured sell-region that doesn't list a particular block, that block is now sold at your **global** sell price instead of being left in the inventory. Previously a globally-priced block would not sell while standing in a sell-region that omitted it.
- **`/sellall` with nothing to sell now tells you** — instead of silently doing nothing, it sends a clear message (new `sell_all_nothing` message in `autosell.yml`).
- **Clearer diagnostics** — with `debug-mode: true`, AutoSell now logs the resolved sell price for each mined block (and flags blocks that aren't priced and will go to the inventory), and warns loudly if the configured `currency` in `autosell.yml` doesn't match a loaded currency.

### Cleaner Startup Logs 🧹

- **A polished startup banner** — a sleek new X-Prison logo in your brand colours, followed by a tidy summary block (version, platform, database, modules enabled, addons, startup time) so you can see the important details at a glance.
- **No more console spam** — the dozens of per-item "Loaded X" lines on boot (every sell price, smelt mapping, enchant file, mine, pickaxe, and each module) are gone from the default output, replaced by concise per-section counts. All the detail is still one toggle away: set `debug-mode: true` to bring back the full per-item logging for troubleshooting.

### Cleaner Reload Logs 🔄

- **Tidy `/xprison reload` output** — reloading no longer floods the console with two lines per module. Instead you get a single clean summary block (e.g. `15/15 modules reloaded` and how long it took). The per-module detail is still available with `debug-mode: true`, matching the startup logs.
- **One broken config no longer breaks the whole reload** — each module now reloads in isolation, so if a single module has a bad config it's reported by name (with the error sent to console) while every other module still reloads successfully. The in-game message tells you exactly which module failed instead of silently stopping.
- **Cleaner error reporting everywhere** — internal errors (database, config, addon and GUI issues) are now logged through X-Prison's own `[X-Prison]` logger with proper colour and prefixes, instead of being dumped as raw, unattributed stack traces. Easier to spot and trace problems in your console and log files.

### Misconfiguration No Longer Breaks Startup 🛡️

- **A typo can't take the whole plugin down anymore** — previously a single bad value (for example an invalid name in `supported-pickaxes`) could throw during startup and stop X-Prison from enabling at all. Bad/unsupported entries are now skipped with a clear warning naming exactly what was ignored, and the server boots normally.
- **One broken module is skipped, the rest still load** — if a module fails to start because of a misconfiguration, it's now disabled and listed in a prominent "Skipped" line in the startup summary, while every other module enables as usual. You get a working server plus an obvious pointer to what needs fixing, instead of a half-started plugin.
- **Optional integrations fail soft** — if a non-essential startup step (placeholders, nicknames, addons, metrics) hits a problem, it's logged as a warning and X-Prison keeps booting without it, rather than aborting. Genuinely critical failures (like the database being unreachable) still disable the plugin cleanly with one clear error message.

### Blocks Fixes 🧱

- **Custom Lucky Blocks no longer vanish on restart** — adding extra Lucky Blocks to `blocks.yml` (beyond the default `SPONGE`) while the server was running would get wiped on the next restart, leaving only `SPONGE`. The shutdown routine was rewriting the whole file from a stale startup copy; it now re-reads your latest `blocks.yml` first, so your added Lucky Blocks are kept.
- **Friendlier handling of bad Lucky Block names** — a mistyped or unsupported block name in the `lucky-blocks` list (e.g. `DIAMONDBLOCK` instead of `DIAMOND_BLOCK`) used to break loading of *all* Lucky Blocks. Now just the invalid entry is skipped with a clear console warning, and the rest keep working.

---

## 2026.2.3.1 (2026-06-17)

### Auto Miner — Web Dashboard Editing ⛏️🖥️

The Auto Miner can now be configured live from the Web Dashboard, with no more hand-editing `autominer.yml` and running `/reload`:

- **Edit upgrade tiers** — create, edit and delete Auto Miner tiers (display name, icon, blocks per cycle, reward multiplier, cycle speed, upgrade cost and currency) straight from the dashboard. Changes are saved to `autominer.yml` and applied live.
- **Edit region block pools** — adjust the weighted blocks each Auto Miner region mines (add, change weights, or remove blocks). The region restarts automatically so the new pool takes effect immediately.
- **Edit settings** — change the fallback earning currency and the legacy-commands toggle from the dashboard.
- **Addon/API:** new object-oriented methods on `XPrisonAutoMinerAPI` (`createTier` / `saveTier` / `removeTier`, `saveRegion`, `getSettings` / `saveSettings`) plus editable `AutoMinerTier`, `AutoMinerRegion` and a new `AutoMinerSettings` model. All additive and backward compatible.

---

## X-Prison Dashboard Addon 1.1.0 (2026-06-17)

### Redesign — Full UI/UX Overhaul

- **New design system across all pages** — the dashboard has been rebuilt for a cleaner, modern, dark-first "control panel" look (bundled Inter font, refined cards and depth, tuned spacing). No feature, permission, or data behaviour changed.
- **Grouped sidebar navigation** — the nav is now organised into Overview, Players, Economy, Gameplay, Server, and Danger sections; disabled modules show a lock icon + tooltip, and empty groups are hidden based on permissions.
- **New top bar** — the dark / light theme toggle and a user menu (account name, Change Credentials, Logout) now live in a persistent top bar instead of the sidebar footer.
- **Accessibility & polish** — keyboard navigation, focus trapping, and screen-reader labels on all dialogs/menus/tabs/toggles; automatic "reduce motion" support; an animated live online-players list; and skeleton loading states throughout.

---

## 2026.2.3.0 (2026-06-16)

### Auto Miner — Major Revamp ⛏️

The Auto Miner has been completely overhauled from a simple "run these commands" timer into a real progression feature:

- **Simulated real mining** — Instead of handing out fixed command rewards, the Auto Miner now actually "mines" blocks from a configurable block pool and sells them through your real economy: **AutoSell prices, pickaxe enchants, rank/global/personal multipliers all apply**, exactly as if the player were mining by hand. The better the pickaxe and the richer the region's blocks, the more they earn while AFK.
- **Upgrade tiers** — Players now upgrade their Auto Miner through configurable tiers (more blocks per cycle, higher reward multiplier, faster cycles). Define as many tiers as you like in `autominer.yml`, each with its own cost and currency.
- **New `/autominer` GUI** — Opens a clean hub showing time left, current tier, estimated income per cycle, lifetime stats (blocks mined & money earned) and a one-click upgrade button.
- **Fully configurable GUI** — Every item in the `/autominer` menu (status, statistics, upgrade, max-tier and close buttons, plus the background filler) can have its material, slot, display name and lore customised from the `gui:` section of `autominer.yml`. Lore lines support placeholders (`%time_left%`, `%tier%`, `%income_per_cycle%`, `%upgrade_cost%`, etc.) so you can freely reorder, reword, remove or translate any line. The status and upgrade icons can optionally follow the player's tier icon automatically.
- **Lifetime statistics** — The Auto Miner now tracks how many blocks it has mined and how much it has earned for each player, persisted across restarts.
- **Per-region block pools** — Each Auto Miner region defines a weighted list of blocks it mines (e.g. mostly stone with a chance of diamonds), set directly in `autominer.yml`.
- **New admin commands** — `/aam settier <player> <tier>` and `/aam resetstats <player>`, alongside the existing time give/remove.
- **Pickaxes still level up** while AFK mining, just like before.
- **Backwards compatible** — Old configs keep working: regions without a block pool still run their legacy command rewards, and a default tier is used if none are defined. Existing player data is migrated automatically (new tier/stats columns are added to the database on startup).

### New Placeholders

Added PlaceholderAPI & MVdW placeholders for Auto Miner progression — use them in scoreboards, holograms and menus:

- `%xprison_autominer_tier%` — current tier number
- `%xprison_autominer_tier_name%` — current tier display name (coloured)
- `%xprison_autominer_blocks_mined%` (and `%xprison_autominer_blocks_mined_formatted%`) — lifetime blocks mined by the Auto Miner
- `%xprison_autominer_money_earned%` (and `%xprison_autominer_money_earned_formatted%`) — lifetime money earned by the Auto Miner

### Developer API

- Added `getTier`, `setTier`, `getBlocksMined`, `getMoneyEarned` and `getEstimatedIncomePerCycle` to the AutoMiner API, plus a new cancellable `PlayerAutoMinerTierUpgradeEvent`.
- Added offline/UUID-based AutoMiner API methods so addons can read and edit any player's Auto Miner without them being online: `getAutoMinerTimeOffline`, `getTierOffline`, `getBlocksMinedOffline`, `getMoneyEarnedOffline`, `setAutoMinerTimeOffline`, `addAutoMinerTimeOffline`, `setTierOffline` and `resetStatsOffline`.
- Exposed the AutoMiner tier ladder (`getTiers()`) and each region's weighted block pool (`AutoMinerRegion#getBlockPoolWeights()`) and name (`AutoMinerRegion#getRegionName()`) through the API. (These power the new Auto Miner page in the Web Dashboard addon.)

### Bug Fixes

- **Leaderboards now update offline players after a season reset** — when you reset all player data (Season Reset), external leaderboard plugins such as ajLeaderboards kept showing the old stats for players who weren't online, while online players reset correctly. This happened because X-Prison's placeholders returned no value when asked about an offline player, so the leaderboard plugin held on to its last-known number. X-Prison now answers placeholder requests for offline players directly from the database, so leaderboards refresh to the correct (reset) values for everyone. Affected placeholders include blocks & weekly blocks, currency balances, rank, prestige, rebirth, Auto Miner tier/stats and gang info.

---

## X-Prison Dashboard Addon 1.0.4 (2026-06-16)

### New Features

- **Auto Miner page** (`/autominer`) — a new sidebar page showing your Auto Miner configuration at a glance: the full upgrade **tier ladder** (icon, blocks per cycle, reward multiplier, cycle speed, upgrade cost) and a card per **region** with its world and a visual breakdown of its weighted block pool. Shows "Module Disabled" in the nav when the Auto Miner module is off.
- **Auto Miner tab on the Player detail page** — view a player's time left, current tier and lifetime stats (blocks mined & money earned), and manage them: add/set time, set tier, and reset lifetime stats. Works for **offline** players too, and every change is audit-logged.
- **Players list** now has an Auto Miner column (time + tier) at wider screen sizes.
- **Two new staff permissions** — `AUTOMINER_VIEW` and `AUTOMINER_MANAGE` — selectable in the Staff manager.

---

## 2026.2.2.13 (2026-06-14)

### Improvements

- **Vault Economy Hook is now configurable** — The Vault Economy Hook addon now ships with a `config.yml` where you choose which X-Prison currency name Vault registers as (`currency-name`). Leave it as `vault` to add Vault as a separate currency (default), or set it to `money` (or `tokens`/`gems`) to have Vault transparently back that built-in currency — every config that already uses that name then runs on Vault with **no edits required**. Optional `display-name`/`prefix`/`suffix` overrides let you customise how the currency is shown. A console warning is printed when Vault replaces a built-in currency.
- **Tab completion for all `/mines` subcommands** — Mine names are now suggested when typing commands like `/mines reset`, `/mines panel`, `/mines tp`, `/mines rename`, `/mines delete`, `/mines redefine`, `/mines addblock`, `/mines settp`, and `/mines save`. `/mines reset` also suggests `all` as an option.
- **Tab completion for `/setrank`** — Suggests online player names for the first argument and rank IDs for the second.
- **Tab completion for `/prestigeadmin`** — Suggests `set`, `add`, and `remove` for the first argument and online player names for the second.

### Developer API

- **Non-blocking leaderboard & lookup reads** — Async variants were added for the heavier database reads so addons can fetch them without freezing the server: top-by-rank/prestige/rebirth/gang-value, offline rank/prestige/rebirth lookups, currency balance & balance leaderboard, and player history now have `…Async` methods that return a future.
- **Clearer currency results** — New `tryAddBalance` / `tryRemoveBalance` / `tryTransferBalance` methods report exactly what happened (success, insufficient funds, unknown currency, invalid amount, or cancelled) instead of just true/false, plus an `addBalanceBulk` helper for paying many players at once.
- **Leaderboard pagination** — Every "top players" lookup now accepts an optional offset so addons can page through results, matching what the balance leaderboard already offered.
- **More control over mines, multipliers, skins & pickaxes** — Addons can now rename a mine and change its timed-reset interval, read the time left on a global or personal multiplier, set a pickaxe's enchant activation count, and conveniently fetch a player's active pickaxe skin.
- **New events to hook into** — Added events for setting a player's balance, changing a pickaxe skin, renaming a mine, and entering/leaving an AutoMiner region (the balance, skin, and mine events can be cancelled).

---

## X-Prison Discord Sync Addon 1.2.0 (2026-06-03)

### New Features

- **Persistent leaderboard messages** — The leaderboard scheduler now edits its existing Discord message in-place instead of posting a new one on each run. Keeps the leaderboard channel to a single live-updating embed per board. Message IDs are persisted to `leaderboard-message-ids.yml` across restarts; if a message is deleted in Discord the scheduler automatically posts a fresh one. Controlled by `leaderboards.persistent-messages` (default: `true`).
- **Server health monitor** — New `server-health` config section. When enabled, the addon periodically samples server TPS and JVM heap usage and sends a webhook embed to a configured admin channel when thresholds are breached. Each alert type has an independent cooldown to prevent spam. Supported alerts: low TPS (`server-health.tps-alert.threshold`, default: 17.0) and high memory (`server-health.memory-alert.threshold-percent`, default: 85%).
- **Configurable "Linked" Discord role** — Set `role-sync.linked-role-id` to automatically grant a role to every player who links their Minecraft account. The role is granted on both `/link` and admin force-link. It is removed on unlink when `remove-on-unlink` is enabled.
- **Role cleanup on unlink** — New `role-sync.remove-on-unlink` option (default: `false`). When `true`, all configured milestone roles (rank, prestige, rebirth) and the linked role are removed when a player unlinks via `/discord unlink` or `/xpdiscord unlink`.

### Improvements

- **Admin force-link now triggers role sync** — `/xpdiscord link <player> <discord-id>` now calls the full role catch-up sync (granting all already-earned milestone roles and the linked role), matching the behaviour of the player-initiated `/link` flow.

---

## 2026.2.2.11 (2026-06-01)

### Bug Fixes

- **`XPrisonPrestigesAPI#getPrestigeById` now returns the correct cost in unlimited prestige mode** — the cost was incorrectly calculated as `id × increaseCostBy`, completely ignoring the configured base cost and the compound formula used everywhere else. For example, with a base cost of 1,000,000 and a 1.5× multiplier, prestige 5 returned `7.5` instead of `5,062,500`. It now uses the same compound formula (`baseCost × increaseCostBy^(id-1)`) as the rest of the prestige system.
- **Config reload no longer writes duplicate section headers** — when a YAML config file contained an empty section (e.g. `block-rewards: {}`), reloading the plugin would append a second `block-rewards:` block directly below it, producing a file with duplicate keys. Any section that already exists in the player's config (even if empty) is now merged in-memory only; the file is only appended to for completely new top-level sections that are absent entirely.

---

## 2026.2.2.10 (2026-06-01)

### Bug Fixes

- **Rank multipliers now work with external currencies** — rank multipliers defined in `multipliers.yml` for currencies registered by addons were silently skipped at startup because the addon hadn't registered its currency yet when the multipliers module loaded. The plugin now re-evaluates rank multiplier config entries for any currency registered after startup and immediately refreshes rank multipliers for all online players.
- **`/xprison health-check` no longer freezes the server** — the database connectivity check was running on the main server thread, causing a full server hang when the HikariCP connection pool was exhausted or the database was slow to respond. The entire health-check now runs asynchronously; a brief "Running health check…" message appears immediately and the results follow once the check completes.

---

## X-Prison Discord Sync Addon 1.1.0 (2026-06-01)

### New Features

- **Configurable in-game command names and aliases** — The player command (`/discord`) and admin command (`/xpdiscord`) names and their aliases are now fully configurable under `commands.player-command`, `commands.admin-command`, `commands.player-command-aliases`, and `commands.admin-command-aliases` in `config.yml`. Changes take effect after a server restart.
- **`/prison` slash command permission control** — Set `commands.required-role-id` to restrict `/prison` Discord slash commands to members with a specific role. Leave empty to allow everyone (default). A configurable per-user cooldown (`commands.cooldown-seconds`, default: 5 s) prevents command spam.
- **Account link brute-force protection** — `/link` attempts are now rate-limited per Discord user. The default limit is 5 attempts per hour, configurable via `account-linking.max-attempts-per-hour`. Set to `0` to disable.
- **Chat sync role guard** — Set `chat-sync.required-role-id` to restrict which Discord members have their messages relayed to Minecraft. Leave empty to allow everyone (default).
- **All player messages configurable** — Every message the addon sends to players — including `/discord` command responses, error messages, and all admin command output — is now stored in `messages.yml` and customisable without code changes. Reload with `/xpdiscord reload`.

### Bug Fixes

- **Duplicate link code** — Two players generating link codes simultaneously could theoretically receive the same 6-digit code, silently overwriting the other's pending link. Fixed using an atomic `putIfAbsent` retry loop.
- **Player avatar in `/prison player`** — The player head thumbnail was pointing to `crafatar.com` (shut down). Now correctly uses `mc-heads.net`.
- **Link code visible in debug logs** — The 6-digit link code was included in debug-mode log output, creating a minor information leak. The code is no longer logged.

### Improvements

- **Proper Bukkit command registration** — The `/discord` player command was previously implemented as a `PlayerCommandPreprocessEvent` listener, which bypassed Bukkit's command system entirely (no tab completion, no appearance in `/help`, potential conflicts with other plugins). It is now registered as a proper Bukkit command.

---

## 2026.2.2.9 (2026-05-31)

### Removed

- **Item Migrator removed** — the legacy item migration tool (used to upgrade pickaxes from Ultra Prison to X-Prison) has been removed. All servers running X-Prison natively have long since completed migration; the tool is no longer needed and has been dropped to reduce plugin overhead.

---

## 2026.2.2.8 (2026-05-31)

### New Features

- **Addon load priority** — Addon JARs can now declare `X-Prison-Priority` (integer, default `50`) in their manifest; lower values load first. This lets server owners and addon developers control which addons initialise first without relying on filesystem ordering.
- **Addon dependencies** — Addon JARs can now declare `X-Prison-Depends` (comma-separated list of addon names) in their manifest. X-Prison guarantees that all declared dependencies are loaded before the addon and will skip any addon whose dependencies are unavailable or form a circular chain, printing a clear console warning in both cases.

### Bug Fixes

- **Player history timestamps now show the correct time** — history entries previously always displayed `00:00:00` because the `created_at` database column was read as a date-only value; it is now read as a full datetime preserving hours, minutes, and seconds.
- **Global multipliers for external currencies survive server restarts** — previously the multiplier module loaded global multipliers before addons had a chance to register their currencies, so those rows were silently discarded; the module now restores any saved multiplier automatically when each external currency is registered.

---

## X-Prison Coinflip Addon 1.0.0

> New separate paid addon — distributed as `X-Prison-Coinflip-1.0.0.jar`, placed in `plugins/X-Prison/addons/`.

### Features

- **Public coinflip lobby** — Players post open wager challenges that any other player can accept. The entire flow is GUI-driven with no command arguments needed.
- **Any currency** — Works with every currency registered in X-Prison. Restrict which currencies are allowed with the `allowed-currencies` config option.
- **Preset + custom amounts** — The Create Challenge GUI shows configurable preset amount buttons. A "Custom Amount" button lets players type any valid wager in chat.
- **Crash-safe escrow** — The wager is written to the database before it is deducted from the player's balance. On the next startup after any crash, all unresolved challenges are detected and refunded automatically. On a clean shutdown, all pending challenges are refunded synchronously before the server stops.
- **House cut** — Optionally take a configurable percentage of the pot (`house-cut` in config). The cut is burned from the economy (not redistributed).
- **Challenge expiry** — Challenges that nobody accepts expire after a configurable timeout and the wager is refunded.
- **Win/loss history** — Every completed flip is recorded in the database. Players can view their own stats with `/coinflip stats` and check the leaderboard with `/coinflip top [currency]`.
- **Fully configurable** — All GUI titles, item names, lore, materials, slot positions, sounds, wager limits, and allowed currencies are configurable in `coinflip.yml`.
- **Fully translatable** — All player-facing messages are in `coinflip-messages.yml`. Both `&` colour codes and MiniMessage are supported.
- **Developer API events** — Fires `CoinflipCreateEvent`, `CoinflipAcceptEvent` (both cancellable), `CoinflipResolveEvent`, `CoinflipExpireEvent`, and `CoinflipCancelEvent` so other plugins can hook into the coinflip lifecycle.

---

## X-Prison Dashboard Addon — Bug Fixes (2026-05-30)

### Bug Fixes

- **Currency ADD now works for external currencies** — currency operations are now dispatched to the Bukkit main thread, so third-party currency handlers (Vault-backed, etc.) run in the correct context.
- **Rank / prestige / rebirth can now be edited for offline players** — the Edit buttons on the Progression tab were previously hidden when a player was offline. All three edits now work regardless of online status; the backend has always supported offline writes.
- **Rank / prestige / rebirth edit shows a dropdown** — clicking Edit now opens a dropdown pre-populated with all configured ranks, prestiges, or rebirths (showing ID and display prefix) and pre-selected to the player's current value. No more guessing numeric IDs. Falls back to a number field when unlimited prestiges are enabled.
- **Dashboard home refreshes every 3 seconds** — TPS, RAM, online player count, and active multipliers now auto-refresh every 3 seconds instead of every 30.
- **Player history timestamps now show the correct time** — history entries displayed `00:00:00` for the time component; this is now fixed (same root cause as the core plugin fix above).

---

## 2026.2.2.6 (2026-05-29)

### New Features

- **Rank-up title & sound** — Players now see a customisable title on screen and hear a sound effect when they rank up. Configure both under the new `rankup-title` and `rankup-sound` sections in `ranks.yml`.
- **Prestige title & sound** — Same feature for the prestige system, configured in `prestiges.yml` under `prestige-title` and `prestige-sound`.
- **Rebirth title & sound** — Same feature for the rebirth system, configured in `rebirths.yml` under `rebirth-title` and `rebirth-sound`.
  - All title strings support `&` colour codes and MiniMessage tags.
  - Configurable timing: `fade-in`, `stay`, and `fade-out` (in seconds) per title.
  - Sound name must be a valid Bukkit Sound enum value (e.g. `UI_TOAST_CHALLENGE_COMPLETE`).
  - Placeholders — ranks: `%rank%`, `%old_rank%`; prestiges: `%prestige%`, `%old_prestige%`; rebirths: `%rebirth%`, `%rebirth_prefix%`.
  - Set `enabled: false` to disable titles or sounds independently without removing the config block.

### Improvements

- **Config auto-migration** — When a plugin update adds new config keys, they are automatically appended to your existing config files on the next server start or `/xprison reload`. Your existing values and comments are never modified; only the missing sections are added at the end of the file.

### Bug Fixes

- **Titles now display correctly on Paper** — The title-sending code previously used an Adventure API bridge that silently no-oped on modern Paper servers. Titles now send via Paper's native Adventure implementation, ensuring they always appear on screen.

---

## 2026.2.2.5 (2026-05-28)

### Improvements

- **Accurate server-platform detection** — The plugin now correctly identifies the running server software (Folia, Paper, Spigot, or Bukkit) at startup and logs the result. The previous detection relied on a Paper class (`com.destroystokyo.paper.Title`) that was removed in Paper 1.19+, meaning MiniMessage was silently disabled on all modern Paper servers. This is now fixed.
- **MiniMessage and Adventure are only initialised on Paper/Folia** — On Spigot or plain Bukkit the Adventure platform is never started. The `use-minimessage: true` config option has no effect on non-Paper servers (as documented); it is now enforced automatically without requiring any manual change.

---

## X-Prison Dashboard Addon — Phase 9 (2026-05-27)

### New Features

**Block Rewards page** (`/block-rewards`)
- Configure block-milestone rewards from the browser without editing `block-rewards.yml` by hand
- View all milestones sorted by block threshold; each row shows the message and command count
- Inline editing: expand any row to edit the MiniMessage message and add/remove commands; Save applies instantly
- Delete any milestone with the ✕ button — takes effect immediately
- Add Reward form at the bottom creates a new entry with a block count, message, and optional commands
- Changes are written to disk and the in-memory reward map reloads instantly — no server restart required
- Respects `BLOCK_REWARDS_VIEW` / `BLOCK_REWARDS_MANAGE` permission levels; sidebar shows "Module Disabled" when the Blocks module is off

---

## X-Prison Dashboard Addon — Phase 8 (2026-05-27)

### New Features

**Responsive design** — All pages now work on mobile and tablet
- Sidebar becomes a slide-out drawer on screens narrower than 1024 px — tap ☰ to open, tap the overlay or navigate to close
- Desktop layout (≥1024 px) is unchanged — sidebar is always visible and static
- A minimal top bar (logo + current page name) is shown on mobile

**Audit Log** (`/audit-log`) — Dedicated page
- Audit log is now a full-page view reachable directly from the sidebar
- Full-height scrollable log — no row cap; uses the available viewport height
- Danger Zone now focuses solely on Broadcast and Season Reset

**Palette → Region Sell Prices auto-sync** — Mines
- Saving a mine palette now automatically adds any new block types to that mine's WorldGuard sell region at a default price of 1.0, so they appear in Sell Prices without manual entry

### Bug Fixes

**HASTE mine effect now saves correctly**
- Bukkit 1.21.x changed `PotionEffectType.getByName()` to return `null` for effects like HASTE; a `Registry.EFFECT` fallback lookup was added so all standard effect names work regardless of server version
- Effect names are now returned in uppercase (`HASTE`, not `haste`) to match what the editor expects

**Last Seen dates are now accurate** — Players page
- The startup player-index backfill previously stamped all players with the same timestamp; it now uses each player's real last-login time from `OfflinePlayer.getLastPlayed()`
- Players who have never logged in since server tracking began fall back to the current time

**Last Seen shows date and time** — Players page
- The column now displays full date + time so players who logged in on the same calendar day can be distinguished

**X-Prison logo set as browser favicon**

---

## 2026.2.2.4 (2026-05-26)

> Stable release. Identical to `2026.2.2.4-BETA` — promoted after testing.

---

## X-Prison Discord Sync Addon 1.0.1 (2026-05-26)

### Bug Fixes
- **Leaderboards not posting** — Fixed a compile error that prevented the leaderboard scheduler from ever starting.

### Changes
- **Removed bomb-explode Discord embed** — The bomb explode notification has been removed.

### New Features
- **Live chat sync (MC ↔ Discord)** — Minecraft chat is now mirrored to a Discord channel and vice versa. Enable via `chat-sync` in the addon config.

---

## X-Prison Discord Sync Addon 1.0.0 (2026-05-26)

> Initial release. Distributed as `X-Prison-Discord-1.0.0.jar`, placed in `plugins/X-Prison/addons/`.  
> See the [Discord Sync](https://github.com/Drawethree/X-Prison/wiki/Discord-Sync) wiki page for full setup instructions.

### Features
- Real-time Discord notifications via webhooks (rank-ups, prestiges, rebirths, gang events, mine resets, multipliers, and more)
- Scheduled leaderboard posts (hourly / daily / weekly)
- Account linking (Minecraft ↔ Discord) with `/discord link`
- Discord slash commands: `/prison player`, `/prison top`, `/prison mine`, `/prison gang`, `/prison server`, `/link`
- Role sync — milestone Discord roles granted automatically on rank/prestige/rebirth
- Bot presence with live player count
- Hot-reload via `/xpdiscord reload`

---

## 2026.2.2.4-BETA (2026-05-25)

### New Features
- **In-game Setup Wizard** — New admins can now run `/xprison setup` to open a guided setup GUI instead of editing YAML files by hand. The wizard covers database type selection (H2 / SQLite / MySQL), MySQL credential editing via sign prompts, and module enable/disable (which opens the existing Module Manager). Clicking **Finish** marks setup as complete and sends a post-setup checklist in chat with the next commands to run for each enabled module.
- **First-run hint** — When setup has not yet been completed, any player with `xprison.admin` permission is reminded on join to run `/xprison setup`.
- **`/xprison health-check`** — Quick diagnostic command (aliases: `healthcheck`, `diagnostics`) that prints a colour-coded status report: database connectivity, supported pickaxe configuration, whether default MySQL credentials are still set, setup wizard completion, and module state consistency. Works from console too.
- **`/xprison dashboard`** (alias: `dash`) — Shows the Dashboard addon URL in chat as a clickable link. URL is auto-detected from the running addon; shows an error if no Dashboard addon is installed.

### Bug Fixes
- **Offline player currency reads** — Currency balances for offline players now show their actual stored value instead of always returning 0. The lookup falls back to a direct database query when the player is not in the in-memory cache.
- **Offline player currency writes** — Setting, adding, or removing currency for an offline player now persists to the database immediately via an upsert query. Previously the change was lost when the player logged in and their data was reloaded from the unmodified DB.
- **`removeBalance` for offline players** — Previously returned `false` and did nothing for players not in the in-memory cache. Now reads the current DB balance, clamps the deduction to prevent going negative, and writes the result back.
- **Multiplier "add" action** — Now correctly extends an existing multiplier's value and duration instead of discarding the request when the multiplier was already active. Also fixed expired-multiplier handling — duration now extends from the current moment.
- **`getRankMultiplier` returning wrong type** — Fixed internal call that was returning a player multiplier instead of a rank multiplier.

---

## 2026.2.2.3-BETA

### Improvements
- **Reduced server load during block breaking** — Enchant processing on each block break now performs significantly less work. Previously, each triggered enchant created its own item wrapper and sent a separate inventory update packet to the client. Now a single wrapper is created for the entire block break, all enchant activations are accumulated into it, and the item is written back to the player exactly once. On an active mine with many players, this reduces item tag reads/writes and client packets by a factor of N+1 (where N is the number of enchants triggered per break).

### Bug Fixes
- **Disabling a module mid-game no longer loses player data** — When a module (Auto-Miner, Blocks, Currencies) was disabled at runtime via `/xp modules`, there was a narrow window where a player who disconnected at that exact moment could have their data dropped. All modules now flush online player data to the database before removing themselves from the save system.

### Improvements
- **Player data loads before you can interact** — Player data (rank, prestige, rebirth, currency, blocks, multipliers, auto-miner time) is now loaded during the login phase, before you can move or interact with anything. Previously there was a short window where commands or block-breaking could run before your data was ready. This is now fully eliminated.
- **Periodic auto-save interval is now configurable** — The `player-data-save-interval` option in `config.yml` controls how often (in minutes) all online player data is saved to the database. Defaults to 5 minutes. Set it to `0` to disable the periodic save entirely if you prefer to rely only on disconnect saves.
- **Safe disconnect during loading** — If a player's connection drops while their data is being loaded from the database, the system now detects this and skips the save step to avoid overwriting good data with empty defaults.
- **Centralized lifecycle management** — Player data load/save for all 7 data-holding modules is now coordinated in one place instead of each module having its own independent join/quit handling.

---

## 2026.2.2.2-BETA

### Improvements
- **Addon system overhaul** — The addon API has been redesigned to be more reliable and easier to use for addon developers.
  - Addons now receive a context object in `onEnable` giving them direct access to the full X-Prison API, a dedicated data folder for their own config files, a prefixed logger, and a helper to register Bukkit event listeners — no more reaching into static singletons.
  - Added a new `X-Prison-Min-Version` manifest attribute that addons can declare to specify the minimum X-Prison version they require. A warning is printed at startup if the requirement is not met.
  - Fixed a resource leak where the addon JAR file handle and class loader were not released on server shutdown, which could prevent the JAR from being replaced while the server was running.
  - Fixed an issue where a failed addon startup would still mark the addon as enabled.
  - Fixed addon manager cleanup on shutdown not fully clearing internal state.
  - Fixed the addon manager GUI showing the addon's internal Java class name instead of its display name.

---

## 2026.2.2.1-BETA

### Bug Fixes
- **Module enable/disable state now persists correctly** — Disabling a module in the admin GUI (`/xp modules`) now saves properly. Previously, disabled modules could re-enable themselves after a server restart, and manual changes made to `config.yml` while the server was running could be lost on shutdown.
- **Prestige progress no longer resets after prestiging** — Fixed a bug where a player's prestige or rank could silently reset shortly after prestiging, especially on busy servers with many players joining at the same time.
- **`/prestige` congratulations message no longer shown when prestige fails** — In rare cases the "Congratulations, you prestiged!" message was displayed even though the prestige was not actually granted due to a payment error. The message now only appears when the prestige is successfully applied.
- **`/maxprestige` now always resets rank correctly** — Fixed an issue where `/maxprestige` could complete without properly resetting the player's rank.
- **`/prestigeadmin` commands now show help on bad usage** — Previously, running `/prestigeadmin` with the wrong number of arguments produced no output. The help menu is now shown whenever the command is used incorrectly.
- **`/prestigeadmin add` no longer does nothing at max prestige** — When the target player is already at max prestige, the admin now receives a clear message explaining this instead of the command silently doing nothing.
- **`/prestigeadmin set/add/remove` changes now save immediately** — Admin prestige changes are now saved to the database right away. Previously they could be lost if the server stopped unexpectedly before the next auto-save.
- **`/prestigeadmin add/remove` no longer causes an error for players who just joined** — Fixed a server error that could occur when using these commands on a player whose data hadn't fully loaded yet.
- **`/prestigeadmin add` reward commands now run for the correct prestige tiers** — Fixed a bug where adding multiple prestiges at once would give reward commands for the wrong tiers, causing some rewards to be skipped.

### New Features
- **Expanded permissions** — 12 new permission nodes are now available across multiple modules, giving server admins fine-grained control over which players and groups can access specific features.
  - `xprison.enchants.admin` — required to use `/createpickaxe` and `/givefirstjoinpickaxe`. Previously these commands required full server operator status, which made them impossible to grant via LuckPerms. Operators still have access.
  - `xprison.value.cooldown.bypass` — bypass the `/value` command cooldown. Previously only server operators could skip this cooldown. Operators still have access.
  - `xprison.enchantmenu` — open the enchant GUI via right-click or `/enchantmenu` command. Defaults to **true** (all players allowed).
  - `xprison.disenchant` — open the disenchant/refund GUI via `/disenchant`. Defaults to **true**.
  - `xprison.sellall` — use `/sellall` to manually sell the inventory. Defaults to **true**.
  - `xprison.autominer.info` — use `/autominer` to check remaining auto-miner time. Defaults to **true**.
  - `xprison.pickaxeskins` — open the pickaxe skins GUI. Defaults to **true**.
  - `xprison.enchants.use.<rawname>` — gate a specific enchant by permission (e.g. `xprison.enchants.use.nuke` restricts Nuke to players with that node). The enchant silently skips for players without the node. If no node is set at all, the enchant remains unrestricted.
  - `xprison.enchants.bypass.worlds` — use enchants in worlds listed under `disabled-worlds` in `enchants.yml`. Defaults to **false** (useful for staff testing).
  - `xprison.blocks.other` — run `/blocks <player>` to view another player's block count. Self-lookup (`/blocks`) remains free for all. Defaults to **true**.
  - `xprison.mines.list` — run `/mines list` to open the mine list view. Previously this required `xprison.mines.admin`; it is now a separate node so non-admin players can view the list. Defaults to **true**.
  - `xprison.gangs.chat` — toggle and use gang chat via `/gang chat`. Defaults to **true**.

---

## 2026.2.2.0-BETA

### Bug Fixes
- Fixed enchant prestige progress (activations) not being tracked correctly — the counter was not saving to the pickaxe, so it always showed 0 in the enchant menu
- Fixed enchant prestige progress display always showing 0 when opening the enchant GUI

### New Features
- **Enchant Prestige System** — All enchantments now support prestiging. Once an enchant reaches its maximum level and enough activations have been accumulated, players can prestige it (SHIFT+LEFT click in the enchant menu). Prestiging resets the enchant level to 0 and permanently increases its reward multiplier. Each enchant has its own prestige settings (max prestige tier, multiplier per tier, required activations formula) configurable in its JSON file.

  **Configuration example** (inside any enchant's `.json` file):
  ```json
  "prestige": {
    "enabled": true,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000 * pow(10, prestige)",
    "multiplierPerPrestige": 0.25
  }
  ```
  - `enabled` — set to `true` to turn on prestiging for this enchant, `false` to disable it entirely.
  - `maxPrestige` — how many times a player can prestige this enchant. In the example above, up to 5 times.
  - `requiredActivationsFormula` — how many times the enchant must trigger before a prestige is available. Supports math expressions; the variable `prestige` refers to the player's **current** prestige tier. In the example: Prestige 1 requires 1,000 triggers, Prestige 2 requires 10,000, Prestige 3 requires 100,000, and so on — each tier is 10× harder than the last.
  - `multiplierPerPrestige` — the reward bonus added per prestige tier. `0.25` means each prestige adds +25% to the enchant's reward. At Prestige 5 the total bonus is +125% (2.25× the base reward).
- **Enchant config auto-update** — When the plugin updates, new settings added to enchant JSON files are automatically merged into your existing files without overwriting any of your customizations. No more manual config merging after updates.
- **Addon API: Enchant Prestige Event** — Addon developers can now listen to and cancel enchant prestige actions via the new `XPrisonEnchantPrestigeEvent`.
- **Addon API: PrestigeableEnchant interface** — Addon developers can now check whether an enchantment supports prestiging and read its prestige configuration through the public API.

---
