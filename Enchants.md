# Enchants

The Enchants module is the pickaxe upgrade system at the heart of X-Prison. Players spend tokens (or other currencies) in the enchant menu to level up 20+ custom enchantments, each granting passive bonuses or active effects when mining. Enchants support prestige (a per-enchant progression reset that multiplies the enchant's effectiveness).

---

## Overview

| Feature | Details |
|---------|---------|
| Storage | JSON files (configs) + Database (player data) |
| Enchant count | 20+ built-in; unlimited custom enchants via JSON |
| Prestige per enchant | Yes — reset an enchant to level 0 for a permanent multiplier bonus |
| Pickaxe level gate | Each enchant can require a minimum pickaxe level |
| World restriction | Specific worlds can have enchants disabled |
| Keep on death | Configurable (default: true) |
| Languages | Names, descriptions and proc messages follow each player's [language](Translations) - built-in enchants since 2026.3.15.0, addon enchants since 2026.3.15.1 ([Addons](Translations#addons)) |

---

## Commands

```
/enchantmenu [player]                 Open the enchant menu (for yourself, or on another player's screen)
/disenchant [player]                  Open the disenchant (sell back) menu
/unsoulbind                           Clear the soulbound owner of the pickaxe you are holding
/createpickaxe <type>                 Admin: open the pickaxe builder for a supported pickaxe type
/givefirstjoinpickaxe [player]        Admin: give the configured first-join pickaxe
```

**Aliases:** `/enchantmenu` → `/enchmenu`; `/disenchant` → `/de`, `/dise`, `/disenchantmenu`, `/dismenu`;
`/unsoulbind` → `/clearsoulbind`; `/createpickaxe` → `/cpickaxe`, `/createpick`

You can also open the enchant menu by right-clicking air or a block while holding a pickaxe (configurable via `open-enchant-menu-action` in `enchants.yml`).

To make that right-click open **your own menu** instead - a hub with the enchant menu as one button on it - set `open-enchant-menu-command` to that menu's command (for example `pickaxemenu`). It runs as the player, so their permissions apply, and the button that returns them to the enchant menu is simply `/enchantmenu`. Leaving it empty, which is the default, keeps the built-in menu. The command is dispatched the same way it would be if the player typed it, so it works both with plugins that register a real command and with menu plugins such as DeluxeMenus that open a menu straight from the chat event without registering one. `open-enchant-menu-action` still decides *when* the click fires; this key only decides *what* it does, so clearing one line restores stock behaviour.

---

## Upgrading & the Enchant Upgrade Menu

Clicking an enchant in the main enchant menu opens that enchant's own **upgrade screen** (the `enchant_upgrade_menu` section of `enchants.yml`). From there players can:

- **Buy levels in bulk** — dedicated buttons for **+1, +5, +25, +50** and **MAX** (as many levels as they can afford). Each button shows the exact number of levels and the total price before purchasing.
- **Toggle the enchant on or off, personally** — an **ENABLED / DISABLED** button lets each player switch an enchant off for themselves. A disabled enchant simply won't trigger while mining, and the choice is stored on the pickaxe (so it survives relogs and doesn't affect other players).
- **Prestige** — for prestige-enabled enchants, the Prestige button appears here too.
- **Closing it takes you back where you were** — see [Returning to the page you left](#returning-to-the-page-you-left).

Everything on this screen — the title, size, info icon, each upgrade button (which you can add, remove or re-price), the toggle look, and the prestige/back buttons — is configurable. The upgrade amounts are **not hard-coded**: change the `amount` of any button (an integer, or `max`) to offer whatever tiers you like.

Upgrade button names and lore accept these placeholders:

| Placeholder | Renders |
|-------------|---------|
| `%amount%` | Levels this click buys |
| `%from_level%` / `%to_level%` | The current level and the level after the purchase (max level on the `max` button) |
| `%cost%` | Total price of the click. On the `max` button: the total price of every remaining level up to max level (`∞` for enchants with no level ceiling) |
| `%currency%` / `%max_level%` | Currency name and the enchant's level ceiling |
| `%chance%` | Proc chance at the current level |
| `%next_chance%` | Proc chance at `%to_level%`, i.e. after that button's purchase. On the `max` button it is the chance at max level |

`%chance%`, `%next_chance%` and the `max` button's `%cost%` were added in 2026.3.11.1. They are not in the default lore, so add them to the buttons where you want them:

```yaml
enchant_upgrade_menu:
  upgrade_buttons:
    max:
      lore:
        - ' <italic:false><green>▎</green> <white>Upgrade towards </white><green>Level %to_level%</green>'
        - ' <italic:false><green>▎</green> <white>Price to max: </white><green>%cost%</green> <white>%currency%</white>'
        - ' <italic:false><green>▎</green> <white>Chance: </white><green>%chance% → %next_chance%</green>'
```

### Colouring the upgrade menu title

The title supports two placeholders:

| Placeholder | Inserts |
|---|---|
| `%enchant%` | The enchant's display name **with** the colours defined in its own JSON (e.g. `<yellow>Blessing</yellow>`) |
| `%enchant_plain%` | The same name **without** any colours, so the title's own colour applies |

Because `%enchant%` already carries its own colour, wrapping it in a colour has no visible effect — the enchant's colour wins:

```yaml
# Stays yellow/light purple/etc. — the <dark_gray> is overridden by the enchant's own colour
title: '<dark_gray>%enchant%</dark_gray>'

# Actually renders dark gray for every enchant
title: '<dark_gray>%enchant_plain%</dark_gray>'
```

**On the pickaxe itself**, each enchant line in the pickaxe lore reflects its state:

- An enchant at its **max level** shows a configurable **MAX** badge in place of the number — set `Pickaxe.max-level-format` in `enchants.yml` (raw MiniMessage; leave empty to always show the plain level).
- An enchant a player has **toggled off** is restyled with `Pickaxe.disabled-format` (ships as a struck-through, greyed line with a red **[OFF]** tag). Leave it empty to render toggled-off enchants the same as active ones.

The two combine: an enchant that is **both maxed and toggled off** keeps its MAX badge inside the disabled styling (`Explosive MAX [OFF]`), because `%Level%` in `disabled-format` resolves to the `max-level-format` badge once the enchant is maxed.

---

## Enchant Categories

### Passive — always active
| Enchant | Effect |
|---------|--------|
| Efficiency | Increases mining speed |
| Fortune | Extra blocks broken per swing |
| Unbreaking | Reduces durability loss |
| Haste | Applies Haste potion effect |
| Speed | Applies Speed potion effect |
| Jump Boost | Applies Jump Boost potion effect |
| Night Vision | Applies Night Vision potion effect |
| AutoSell | Auto-sells blocks (replaces toggle) |
| Fly | Applies Fly when mining |

### Currency Rewards — chance-based drops
| Enchant | Effect |
|---------|--------|
| Token Finder | Chance to drop tokens per block |
| Gem Finder | Chance to drop gems per block |
| Salary | Chance to drop money per block |
| Charity | Splits currency reward with online players |
| Blessing | Token reward broadcast to nearby players |
| Gang Value Finder | Contributes value to player's gang |
| Prestige Finder | Drops currency scaled to prestige level |
| Prodigy | Money payout that scales with the player's **pickaxe level** |

### Key & Item Rewards
| Enchant | Effect |
|---------|--------|
| Key Finder | Chance to drop crate keys |
| Key-Alls | Chance to give a key to all online players |
| Voucher Finder | Chance to drop command vouchers |
| Robot Finder | Chance to drop autominer time items |
| Pet Finder | Chance to drop pet eggs (requires the Pets addon) |

### Area of Effect
| Enchant | Effect |
|---------|--------|
| Explosive | Breaks blocks in a radius |
| Nuke | Clears the entire mine. Set `removeBlocks: false` in `nuke.json` to make it **reward-only** — it then pays for the mine without destroying it, which is cheaper but means the payout costs the mine nothing. |
| Layer / Jackhammer | Breaks an entire horizontal layer |
| Laser Beam | Breaks a straight line of blocks |
| Second Hand | Chance to **virtually** mine 1 extra block — you are paid for it, but it is left standing — then procs your enchants a second time |
| Sixth Hand | The same, for 6 blocks at once |
| Doomfall | Rains TNT onto the mine — several strikes per proc, each destroying a sphere where it lands |
| Prism Break | Crystals shatter a radius of blocks and grant a bonus Tokens + Gems payout on top |

Since **2026.3.0.4** all area enchants — the four above *and* every add-on area enchant (Drill,
Cluster Bomb, the Animated Enchants packs, …) — run through one shared engine, so the settings
below behave identically on all of them.

#### Shared area-enchant settings

These keys are optional in any area enchant's `.json`. Leave them out and the enchant behaves
exactly as it always has.

| Key | Type | Default | What it does |
|-----|------|---------|--------------|
| `removeBlocks` | boolean | `true` | Whether the blocks are actually destroyed. `false` makes the enchant **reward-only**: the player is paid for the blocks but nothing is broken, no block state changes and no update packets are sent — the cheapest way to run an area enchant. |
| `eventStrategy` | string | `PER_BLOCK` | How the break is announced to the rest of the server (see below). |
| `maxBlocks` | int | `0` | Safety cap on how many blocks a single proc may affect. `0` means no cap. |
| `countBlocksBroken` | boolean | `false` | Whether the break advances the blocks-broken statistic and pickaxe progression. |
| `currencyToGive` | string | `money` | Currency that auto-sell earnings are paid into. |
| `message` | string | *(none)* | Proc message; supports `%amount%` and `%currency%`. Empty disables it. |

**`eventStrategy` values**

| Value | Cost per proc | Who sees the break |
|-------|---------------|--------------------|
| `PER_BLOCK` | One Bukkit event per block | **Everything.** Any third-party plugin (mine resets, protection, jobs/quests) observes each block, and per-block protection can veto individual blocks. This is the default and the most compatible. |
| `AGGREGATE` | One event per proc | X-Prison's own systems only — quests, battle pass, block boosters, blocks statistics, lucky blocks. Plugins that only listen to the Bukkit event will **not** see these breaks. |
| `NONE` | Nothing | Nobody. The enchant still sells/drops and pays out, but announces nothing. Fastest. |

> **Upgrading:** the old `useEvents: true/false` key still works and is mapped automatically
> (`true` → `PER_BLOCK`, `false` → `AGGREGATE`), so **no config changes are required**. If both
> keys are present, `eventStrategy` wins.

> **Reward-only enchants are always silent.** With `removeBlocks: false` the strategy is forced to
> `NONE` and the break does **not** count toward a mine's reset percentage — nothing was destroyed,
> so reporting it as broken would reset a mine that is still full.

#### Bonus currency rewards — `bonusRewards`

Any enchant that supports it can pay extra currencies on top of whatever the blocks are worth.
Prism Break is the bundled example. Each key is a currency name, each value a formula in `level`
(the enchant level):

```json
"bonusRewards": {
  "TOKENS": "level * 400",
  "GEMS": "level * 4"
}
```

Currencies that are missing or disabled on your server are skipped silently, so a bundle that
mentions a currency you do not run still works. Prestige scales these rewards like any other payout.

#### Pickaxe-level payouts — `pickaxeLevel`

Prodigy's `amountToGive` formula gets two variables beyond the usual `level`:

| Variable | Meaning |
|----------|---------|
| `pickaxeLevel` | The player's current pickaxe level |
| `maxPickaxeLevel` | The highest level configured on **your** server |

That second one is what lets a payout scale across whatever ladder you actually run rather than a
hard-coded ceiling — `"level * (pickaxeLevel / maxPickaxeLevel) * 1000"` behaves identically on a
300-level server and a 5000-level one. With the Pickaxe Levels module disabled both fall back to
`1`, so the enchant keeps paying its smallest amount instead of silently paying nothing.

#### Doomfall's strike settings

| Key | Type | Default | What it does |
|-----|------|---------|--------------|
| `strikes` | int | `8` | TNT dropped per proc. Capped at 64. |
| `radius` | int | `4` | Blocks destroyed around each impact. Capped at 16. |
| `spread` | int | `12` | How far from the broken block the strikes scatter. |
| `fallHeight` | int | `20` | How far above the impact the TNT spawns. |
| `fallTicks` | int | `14` | How long the fall takes. |

The caps are hard limits, not suggestions: `strikes × radius` decides how many blocks one proc
scans, so they are what stops a careless config from stalling a tick. The TNT is cosmetic — it is
never a real explosion, damages nothing, and is removed on impact. With the pickaxe's **Enchant
Animations** setting off, the break resolves instantly and no TNT is spawned at all.

### Multiplier Enchants
| Enchant | Effect |
|---------|--------|
| Token Merchant | Multiplies token rewards |
| Gem Merchant | Multiplies gem rewards |
| Block Booster | Temporarily doubles blocks-broken stat |
| Super Token Miner | Multiplies **Token Finder's** tokens only, reaching 1001x at level 100 |

#### Scoping a multiplier to one enchant — `sourceEnchant`

| Key | Type | Default | What it does |
|-----|------|---------|--------------|
| `sourceEnchant` | string | *(empty)* | `rawName` of the only enchant whose payout this multiplier applies to. Empty or missing means **every** source of that currency during a break is multiplied. |

Token Merchant, Gem Merchant and Super Token Miner ship with this set (`tokenfinder`, `gemfinder`
and `tokenfinder`), which is what their menu descriptions have always promised.

> **Changed in 2026.3.9.0.** Before this release the merchants multiplied *everything* of that
> currency a player received while mining — Salary, Key Finder, Charity, lucky-block payouts and
> addon rewards included — despite their descriptions naming a single enchant. To get the old
> behaviour back, delete the `"sourceEnchant"` line from the enchant's `.json`.

---

## The 2026.3.9.0 enchants at a glance

All seven cost **Gems** and sit together at the end of the Gem tab, clear of every bundled addon.

| Enchant | Slot | Chance at max | Effect |
|---------|------|---------------|--------|
| Second Hand | 38 | 10% | Virtually mines 1 block, then procs your enchants again |
| Sixth Hand | 39 | 5% | Virtually mines 6 blocks, then procs your enchants again |
| Double Strike | 40 | 8% | Procs every enchant on the pickaxe a second time |
| Prism Break | 41 | 0.8% | Shatters a radius and grants bonus Tokens + Gems |
| Doomfall | 42 | 0.8% | Rains TNT onto the mine, 8 strikes each blasting a sphere |
| Prodigy | 43 | 0.275% | Money payout scaling with pickaxe level |
| Super Token Miner | 44 | 100% | Multiplies Token Finder's tokens, 1001x at level 100 |

Casual bundle numbers differ (lower max levels and costs) but reach the same percentages at max.

> **Slots and addons.** Every X-Prison enchant addon - Voucher Finder, Robot Finder, Pet Finder,
> Bomb Finder, Drill, Cluster Bomb, Echo Booster, Lucky Block, Vanguard, Ascendant - also ships on
> the Gem tab. The menu automatically relocates anything that collides, so nothing is ever hidden,
> but *which* enchant moves depends on plugin load order. Keeping slots distinct is what makes the
> layout identical on every server.

---

## Re-proc Enchants

**Second Hand**, **Sixth Hand** and **Double Strike** can run a pickaxe's enchants a *second time*
on the same block break. Double Strike does only that; the two hands also pay for the virtual
blocks they mine.

The second pass rolls **every** block-break enchant on the pickaxe again — area enchants included —
each against its own chance.

**Re-procs never chain.** Second Hand, Sixth Hand and Double Strike are skipped inside the second
pass, so one block break can never cost more than two enchant passes no matter how many of them a
player stacks. Two of them proccing on the same break still produce exactly one extra pass.

A hand enchant's blocks are **reward-only**: they are priced, sold and paid exactly like real
blocks — auto-sell, Fortune and sell multipliers all apply — but nothing is destroyed and the
mine's reset counter never advances, so a virtual block cannot empty a mine.

| Key | Type | Default | What it does |
|-----|------|---------|--------------|
| `blocks` | int | `1` | How many virtual blocks one proc mines. Values below `1` are clamped to `1`. |

The blocks are picked nearest-first around the block that was broken, skipping air and anything
outside the enchant region. `removeBlocks` and `eventStrategy` are **forced** to `false` / `NONE`
for these enchants and cannot be configured otherwise.

Double Strike has no prestige tier: prestige scales an enchant's payout, and Double Strike has no
payout of its own to scale.

---

## Permissions

| Permission | Description |
|-----------|-------------|
| `xprison.enchants.admin` | `/createpickaxe` and `/givefirstjoinpickaxe` |
| `xprison.enchantmenu` | Open the enchant menu (command and right-click) |
| `xprison.disenchant` | Open the disenchant menu |
| `xprison.enchants.use.<rawName>` | Use a specific enchant. Only an explicit **deny** has an effect - unset means allowed |
| `xprison.enchants.toggle` | The ENABLED / DISABLED button in an enchant's upgrade menu (allowed unless denied) |
| `xprison.enchants.pickaxeslot` | The Pickaxe Slot button (allowed unless denied) |
| `xprison.enchants.settings` | The [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) button (allowed unless denied) |
| `xprison.pickaxe.unbreakable` | Keep pickaxe unbreakable regardless of Unbreaking level |
| `xprison.enchants.bypass.worlds` | Use enchants in the worlds listed under `disabled-worlds` in `enchants.yml` |
| `xprison.unsoulbind` | `/unsoulbind` |
| `xprison.soulbind.bypass` | Use a pickaxe soulbound to somebody else (staff) |

---

## PlaceholderAPI

| Placeholder | Returns |
|-------------|---------|
| `%xprison_pickaxe_level%` | Current pickaxe level |
| `%xprison_pickaxe_progress%` | Progress bar toward next pickaxe level |
| `%xprison_pickaxe_value%` | Everything spent on the held pickaxe's enchants, grouped per currency (`✪1.24M Tokens, ✧45.3k Gems`) |
| `%xprison_pickaxe_value_[currency]%` | Only that currency's share, formatted |
| `%xprison_pickaxe_value_[currency]_raw%` | Only that currency's share, as plain digits |
| `%xprison_enchant_level_[rawName]%` | The held pickaxe's level of that enchant (`0` if absent) |
| `%xprison_enchant_max_[rawName]%` | That enchant's `maxLevel` (`∞` if unlimited) |
| `%xprison_enchant_prestige_[rawName]%` | The enchant's prestige on the held pickaxe |
| `%xprison_enchant_activations_[rawName]%` | How many times it has procced on the held pickaxe |

---

## Menu Pages

**Since 2026.3.3.0.** The pickaxe menu, the disenchant menu and both admin menus are **paginated**, so there is no limit on how many enchants a currency can have. Page arrows appear at the bottom of the menu as soon as a second page is needed, and stay hidden while everything fits on one — a small setup looks exactly as it always did.

Two options per menu, under `enchant_menu` and `disenchant_menu` in `enchants.yml`:

| Option | Meaning |
|---|---|
| `enchant_slots` | Which slots hold enchant icons, and the order overflow fills them. Defaults to the middle four rows (slots 9-44). |
| `previous_page` / `next_page` | The page arrows. Support `%page%` and `%total_pages%` in name and lore. |

Each enchant still chooses its own position with `gui.slot` in its JSON file, plus an optional `gui.page` (1-based, defaults to `1`). The disenchant menu uses `refund.guiSlot` and `refund.guiPage` so the two menus can be laid out independently.

**Overflow is automatic.** If an enchant cannot get the slot it asked for — because another enchant already claimed it, or because the slot is not listed in `enchant_slots` — it is moved to the next free slot and pushed onto a later page if needed. Two consequences worth knowing:

- Enchants can no longer silently disappear. Previously, two enchants sharing a slot meant one of them was invisible, and *which* one varied between restarts.
- A slot number that does not exist in the menu can no longer stop the menu from opening.

When two enchants want the same slot, the one with the **lower `id`** keeps it and the other moves. This is stable across restarts, so your layout will not shuffle on its own.

**Slots are per currency.** The pickaxe menu draws one grid per currency tab, so a Money enchant and a Gem enchant can both sit on page 1 slot 19 and never meet. Only enchants priced in the *same* currency can ever contend for a slot, and `/xprison lint` judges them the same way — since 2026.3.8.4 it no longer reports a clash between two enchants that live in different tabs, and it ignores enchants with `"enabled": false`, which are never drawn at all. A clash it does report is a warning rather than an error, because the overflow above means the second icon moves rather than disappears.

> **Upgrading from an earlier version:** if you use the EchoBooster, ClusterBomb or LuckyBlock addons, their icons used to sit on the bottom row beside the currency tabs (slots 51-53), which is outside the default grid. They now move into the main grid with everything else. To pin them back where they were, add those slots to `enchant_slots`, or give the enchant a `slot` inside the grid in the addon's own JSON file.

Your addons do not need updating for any of this.

> **Hide Maxed Enchants:** while a player has that [Pickaxe Setting](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) turned on, the pickaxe menu ignores `gui.slot` / `gui.page` and packs the remaining enchants into `enchant_slots` in enchant-id order, so hiding an enchant leaves no hole behind. Turning the setting off restores the exact layout you configured.

### Returning to the page you left

**Since 2026.3.8.2.** The page a player is on is remembered for as long as they stay inside the
enchant menus. Page across to the enchants they are working on, open one, close it — and they land
back on that page, on the same currency tab, with the same filter still applied. Before this they
were returned to page one every time.

This covers every screen reached from the enchant menu:

| Screen | Returns to your page |
|---|---|
| An enchant's upgrade menu | On close, and on its back button |
| Disenchant | On close |
| Pickaxe Slot | On close |
| Pickaxe Settings | On its back button |
| Enchant Notifications | Back walks out through Pickaxe Settings and onto your page |
| Pickaxe Skins, Pickaxe Quality | On close |

Nothing to configure, and nothing changes for a setup that fits on a single page. `/disenchant`
opens the disenchant menu on its own, with no enchant menu behind it, so that path still starts on
page one.

## Filtering the enchant list

**Since 2026.3.6.0.** With addons installed a player can have well over thirty enchants across
several pages. A filter button, configured under `enchant_menu.filter` in `enchants.yml`, cycles the
list through four views:

| Filter | Shows |
|--------|-------|
| **All enchants** | Everything, in the layout you configured |
| **Affordable** | Only enchants the player can buy the next level of right now |
| **Not maxed** | Only enchants with something left to do — levels to buy, or a prestige ready to claim |
| **Owned** | Only enchants the player already has at least one level of |

Anything other than *All enchants* packs the results together the way Hide Maxed Enchants does, so
filtering never leaves holes in the grid. The choice is remembered for each player until the server
restarts.

Two placeholders are available on the button's `name` and `lore`: `%filter%` is the current view and
`%next_filter%` is what one more click gives you. The four display names live under
`enchant_menu.filter.names`, so you can rename or translate them. Set `enabled: false` to remove the
button entirely.

The filter and the [Hide Maxed Enchants](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings)
setting stack — with both on, a player sees only unfinished enchants matching the current filter.

> The default slot is **8**. If you have moved things around, make sure nothing else claims that
> slot; `/xprison lint` reports GUI slot collisions for you.

## Maxed enchants glow

**Since 2026.3.8.4.** A finished enchant's icon carries the enchanted glint, so a player can see at a
glance what is left to buy without reading `%current_level% / %max_level%` on every icon.

"Finished" is deliberately careful about prestige:

| Enchant state | Glows? |
|---------------|--------|
| Below max level | No |
| Max level, does not prestige | **Yes** |
| Max level and max prestige | **Yes** |
| Max level with a prestige ready to claim | No — there is still something to click |

It is on by default in all three menus that draw enchant icons, and each has its own switch:

```yaml
enchant_menu:
  item:
    glow_when_maxed: true

disenchant_menu:
  item:
    glow_when_maxed: true

enchant_upgrade_menu:
  enchant_display:
    glow_when_maxed: true
```

The glint is purely cosmetic — no vanilla enchantment is added to anything the player can take out
of the menu, and the enchantment text stays hidden on the tooltip. It pairs naturally with
[Hide Maxed Enchants](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings) and the
**Not maxed** filter above: use those to remove finished enchants from the list, or the glow to keep
them on screen but obviously done.

## Marking the selected currency category

**Since 2026.3.3.1.** The Tokens / Gems / Money buttons support a **`%selected%`** placeholder in their `name` and `lore`, so players can see at a glance which category they are looking at. It renders one of two configurable texts:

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

The category currently on screen gets `selected`; every other category gets `unselected`. Set either value to an empty string and the `%selected%` line is removed from that state's tooltip entirely instead of leaving a blank gap.

The disenchant menu has its own `disenchant_menu.currency-status`, and both admin menus use the same settings as their player-facing counterparts.

> On an existing server, add `%selected%` to your `currency-enchants-items` `lore` (or `name`) yourself — your current lore is never overwritten on update, so nothing changes until you do. The `currency-status` block itself is added to your config automatically.

## Configuration Tips

**Creating custom enchants** — copy `custom-enchant.json` or `custom-currency-enchant.json` from the enchants folder, rename it, and reload. See [Creating Custom Enchants](https://github.com/Drawethree/X-Prison/wiki/Creating-Custom-Enchants).

**Enchant prestige** — once an enchant is at `maxLevel` and has procced enough times, the player can prestige it from its upgrade menu: it drops back to level 0 and permanently gains `prestige.multiplierPerPrestige` (`0.1` = +10% per prestige). The activations needed are `prestige.requiredActivationsFormula` (`prestige` is the tier being bought, so `2000 * pow(10, prestige)` grows each time), capped at `prestige.maxPrestige`. It is per enchant and per pickaxe - the player's server prestige plays no part.

**Max level** — set `maxLevel` in the enchant JSON. Set to `-1` for unlimited levels.

**Pickaxe level gate** — set `pickaxeLevelRequired` in the enchant JSON so players cannot purchase the enchant until their pickaxe reaches that level. Enchants a player has not unlocked yet can be hidden behind a configurable **`??? Locked Enchant`** placeholder item (`enchant_menu.locked_item`) instead of revealing their name and stats — set `enabled: false` there to always show the real enchant. In the shipped setups the enchant slots are laid out **left-to-right by required pickaxe level** (early enchants first, higher-gated ones last); each enchant's position is simply its `gui.slot` (plus an optional `gui.page` — see [Menu Pages](#menu-pages)), so you can arrange them however you like.

**Enchant icon lore** — every enchant icon's lore comes from `enchant_menu.item.lore` (and `disenchant_menu.item.lore` / the `enchant_upgrade_menu` lores, which accept the same placeholders):

| Placeholder | Renders |
|-------------|---------|
| `%status%` | Locked / unlocked / maxed status message |
| `%description%` | The `gui.description` lines from the enchant's own JSON |
| `%current_level%` / `%max_level%` | The player's level and the ceiling (`∞` when unlimited) |
| `%base_chance%` / `%chance%` / `%next_chance%` | Proc chance at level 1, at the current level, at the next level |
| `%cost%` / `%refund%` / `%currency%` | Price of the next level, refund for the current one, currency name |
| `%pickaxe_level%` | Pickaxe level this enchant unlocks at |
| `%activations%` | **How many times this enchant has procced on this pickaxe** |
| `%prestige_info%` | Expands into the `prestige_info_lore` block (prestige-enabled enchants only) |

`%activations%` is the same counter that drives `%prestige_progress%`, so on a prestige-enabled enchant the two always agree. It lives on the pickaxe, so each pickaxe keeps its own tally and a fresh pickaxe starts at `0`. It is not in the default lore on purpose — passive enchants such as Fly, Haste and Night Vision never "proc" and would always read `0`, so add the line only where it makes sense:

```yaml
enchant_menu:
  item:
    lore:
      - ' <yellow>▎</yellow> <white>Times Procced: </white><yellow>%activations%</yellow>'
```

**Pickaxe value wording** — `%xprison_pickaxe_value%` lists one entry per currency the pickaxe's enchants were bought with, in the order those currencies are defined in `currencies.yml`. Change how that line reads under `pickaxe-value` in `enchants.yml`:

```yaml
pickaxe-value:
  entry-format: "%value% %currency%"   # %value% uses the currency's own format/prefix/suffix
  separator: "<gray>, </gray>"          # between two currencies
  empty: "<gray>0</gray>"               # when the held item has no enchants
```

**Worlds without enchants** — list worlds under `disabled-worlds` in `enchants.yml` and no enchant triggers there while mining still counts and pays out as normal; `xprison.enchants.bypass.worlds` lifts it for staff. To switch X-Prison off in a world entirely, use `disabled-worlds` in `config.yml` instead.

**Proc messages** — each player has a master **Enchant Proc Messages** switch and a per-enchant **Enchant Notifications** list in their [Pickaxe Settings](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Settings). Both are stored on the pickaxe; the defaults are `pickaxe_settings.default-states` in `enchants.yml`.

**Choose pickaxe slot** — the enchant menu includes a **Pickaxe Slot** button (`enchant_menu.pickaxe_slot_item`) that opens a *Choose Pickaxe Slot* screen. Players pick which of the 9 hotbar slots their pickaxe lives in; the choice is saved on the pickaxe itself and the pickaxe is automatically moved back to that slot on join, respawn, and pickup so it never drifts around the hotbar. The whole screen — title, size, slot layout, and the selected / available / back / pickaxe-preview items — is configurable under the `pickaxe_slot_menu` section of `enchants.yml`.

---

## Related Pages

- [enchants.yml — Default Config](https://github.com/Drawethree/X-Prison/wiki/enchants.yml)
- [Creating Custom Enchants](https://github.com/Drawethree/X-Prison/wiki/Creating-Custom-Enchants)
- [Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels)
- [Commands & Permissions](https://github.com/Drawethree/X-Prison/wiki/Commands-&-Permissions)
