# Milestones

Milestones turn the big moments in a player's progression into something the whole server notices —
a title on their screen, a sound, a firework, a broadcast in chat, and any commands you want to run.

X-Prison already fires an event every time a player ranks up, prestiges, rebirths or levels their
pickaxe. Milestones simply listen for the ones you care about. Nothing is added to the mining hot
path: the lookup only runs when one of those events actually happens.

Everything lives in **`milestones.yml`**. Milestones are a module, so they switch off like any
other with `modules.milestones` in `config.yml`.

---

## The menu

`/milestones` (also `/milestone`, `/ms`) opens a tab per track — prestige, blocks, playtime and
rebirth — with that ladder laid out below it. Each tab shows the player's live value, how many
milestones they have reached and a bar to the next one. Each milestone shows what it asks for, how
far along they are, what it pays, and whether they have it.

The whole menu is configurable — see [The `gui` block](#the-gui-block) below.

---

## A milestone pays out once

Milestones fire when a threshold is **crossed**, and prestige resets to zero on every rebirth. Each
track therefore remembers the highest value a player has ever reached, and a milestone only fires
above that mark. A player climbing the prestige ladder for the second time does not collect it
again.

Blocks and playtime never go backwards, so nothing changes for them. Prestige and rebirth are the
tracks this matters for.

---

## How an entry works

Each entry under `milestones:` has a name of your choosing and describes one moment:

```yaml
milestones:
  first-prestige:
    type: prestige
    at: 1
    exact: true
    title: '<gradient:#FFD700:#FFA500><bold>PRESTIGE</bold></gradient>'
    subtitle: '<white>You prestiged for the first time!'
    broadcast: '<gradient:#FFD700:#FFA500><bold>PRESTIGE</bold></gradient> <dark_gray>»</dark_gray> <yellow>%player%</yellow> <white>reached their first prestige!'
    sound: ENTITY_PLAYER_LEVELUP
    firework: true
    commands: []
```

| Option | Description |
|--------|-------------|
| `type` | Which moment to watch: `rank`, `prestige`, `rebirth`, `pickaxe-level`, `blocks`, `playtime`, or the key of a track another plugin registered |
| `at` | The value that triggers it — a rank id, a prestige number, a pickaxe level, a block count, a number of minutes played |
| `exact` | `true` fires only when the player lands exactly on `at`. `false` fires whenever they are at or past it. **Ignored by `blocks` and `playtime`** — see below |
| `title` | Big text on screen. Optional |
| `subtitle` | Smaller text under the title. Optional |
| `message` | A chat message to the player alone. Optional |
| `broadcast` | A chat message to everybody online. Optional |
| `sound` | Any Bukkit sound name, e.g. `ENTITY_PLAYER_LEVELUP`. Optional |
| `firework` | `true` launches a firework where the player is standing |
| `commands` | Commands run from console. Optional |
| `description` | What the player has to do, in words, for the menu — e.g. `Reach prestige 1`. Optional; a sensible line is worked out if you leave it |
| `rewards` | The reward lines the menu lists, e.g. `1.2M Tokens`. Display only — `commands` is what actually runs. Optional |
| `material` | Overrides the claimed/locked icon for this one milestone. Optional |
| `custom-model-data` | Model data for that override, for resource packs. Optional |

### Counters: `blocks` and `playtime`

`blocks` watches the player's total blocks broken, as counted by the
[Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks) module. `playtime` watches **minutes
played**, so an hour is `at: 60`.

Both are counters that climb in jumps rather than one step at a time — a single Nuke can move the
block count by thousands, and playtime is checked on a timer rather than every second. Landing
*exactly* on a threshold is therefore mostly luck, so these two fire **once, the moment the
threshold is crossed**, and ignore `exact` entirely. The other four types are unchanged.

```yaml
  first-million-blocks:
    type: blocks
    at: 1000000
    title: '<gradient:#55FFFF:#00AAAA><bold>1,000,000 BLOCKS</bold></gradient>'
    broadcast: '<yellow>%player%</yellow> <white>just broke their millionth block!'
    sound: ENTITY_PLAYER_LEVELUP
    firework: true

  ten-hours-played:
    type: playtime
    at: 600
    message: '<green>Ten hours in. Here is something for your trouble.'
    commands:
      - 'xprison tokens give %player% 5000 -s'
```

---

Every text field and every command supports two placeholders:

| Placeholder | Returns |
|-------------|---------|
| `%player%` | The player's name |
| `%value%` | The value they reached (the rank id, prestige number, pickaxe level) |

All text is raw MiniMessage, exactly like the rest of the plugin — hex colours, gradients and
formatting all work.

---

## `exact: true` versus `exact: false`

This is the one option worth thinking about.

**`exact: true`** is what you want for a one-off celebration. `at: 10` with `exact: true` fires the
moment a player hits prestige 10, and never again.

**`exact: false`** fires *every time the event happens at or above that value*. `at: 10` with
`exact: false` fires at prestige 10, then 11, then 12, and so on forever. That is occasionally what
you want — "every prestige past 10 gets a firework" — but it will spam a broadcast if you are not
careful. When in doubt, use `exact: true`.

---

## Rewarding a milestone

`commands` runs from console, so you can hand out anything your server already supports:

```yaml
  prestige-25:
    type: prestige
    at: 25
    exact: true
    title: '<gold><bold>PRESTIGE 25</bold></gold>'
    broadcast: '<gold>%player% <white>reached prestige <gold>%value%<white>!'
    firework: true
    commands:
      - 'crate give %player% legendary 1'
      - 'tokens give %player% 5000000'
      - 'lp user %player% permission set some.perk true'
```

---

## Adding your own

Add as many entries as you like — the names are yours, and nothing depends on the defaults shipped
in the file. To watch the pickaxe ladder, for example:

```yaml
  pickaxe-level-5000:
    type: pickaxe-level
    at: 5000
    exact: true
    message: '<gradient:#FFD700:#FFA500><bold>PICKAXE</bold></gradient> <dark_gray>»</dark_gray> <white>Level <yellow>%value%</yellow>. Ridiculous.'
    sound: ENTITY_ENDER_DRAGON_GROWL
    firework: true
```

A milestone with an unknown `type` is skipped with a warning naming it, and the rest keep working.
That warning also shows up in the startup digest and in `/xprison health`.

---

## The `gui` block

Nothing about the menu is fixed in code. Both item names and both lore lists are templates you
write, so you can reorder, recolour, translate or delete any line — or build something that looks
nothing like the default.

```yaml
gui:
  title: '<blue><bold>MILESTONES</bold></blue>'
  rows: 6
  filler: BLACK_STAINED_GLASS_PANE
  # Cosmetic frame drawn under everything else - delete an entry to drop that piece.
  decorations:
    tab-row:
      material: BLUE_STAINED_GLASS_PANE
      name: ' '
      slots: [0, 4, 8]
    bottom-row:
      material: BLUE_STAINED_GLASS_PANE
      name: ' '
      slots: [46, 47, 48, 50, 51, 52]
  open-on-next-unclaimed: true
  aliases: [milestones, milestone, ms]
  claimed:
    material: ORANGE_DYE
  locked:
    material: RED_DYE
  milestone-lore:
    - '<red><bold>Information:</bold></red>'
    - '<red>| <white>Milestone: <light_purple>%requirement%'
    - '<red>| <white>Progress: %progress_bar%'
    - ''
    - '<red><bold>Rewards:</bold></red>'
    - '%rewards%'
    - ''
    - '%status%'
  tracks:
    prestige:
      name: 'Prestige'
      description: 'Prestige to unlock incredible rewards!'
      slot: 1
      permission: ''
      icon:
        material: PLAYER_HEAD
        texture: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...'
```

All six tracks — `prestige`, `rebirth`, `rank`, `blocks`, `playtime`, `pickaxe-level` — ship
configured with their own head texture and slot, and a track another plugin registers falls back to
its own name, description and icon until you give it an entry here.

**Placeholders.** In the track lines: `%track%`, `%description%`, `%value%`, `%level%`, `%total%`,
`%progress_bar%`, `%percent%`, `%status%`. In the milestone lines: `%level%`, `%track%`,
`%requirement%`, `%value%`, `%progress_bar%`, `%percent%`, `%status%`, `%status_suffix%`, and
`%rewards%`, which expands to one line per reward using `reward-line`.

**Icons.** Every icon — each track, the claimed and locked items, the page arrows and the close
button — takes a `material`, an optional base64 head `texture`, and optional `custom-model-data`.

**Also configurable:** the command `aliases`, a `permission` per track so a tab can be staff-only,
`format.number` (playtime renders through `time.duration-units` in [config.yml](config.yml)), the progress bar length, symbol, wrapper and percent format,
and every line under `status`.

**Long ladders.** With `open-on-next-unclaimed: true` the menu opens on the page holding the
milestone the player is working toward rather than page one. Set it to `false` to always start at
the beginning.

Every value falls back to its default, so an existing `milestones.yml` keeps working untouched and
picks up the block on first start.

---

## Turning it off

Set `modules.milestones: false` in `config.yml`, or `enabled: false` at the top of this file, to
switch the whole system off, or simply delete the
entries you do not want. **Deleted entries stay deleted** — the config updater will not put them
back on the next update.

---

## For developers

Since **2026.3.8.0** milestones have their own API, `api.getMilestonesApi()`, and fire a
cancellable `PlayerMilestoneReachedEvent` before every payout. Ladders, a player's level on each
track and the high-water marks that stop a milestone paying out twice are all readable and
writable from other plugins.

**Tracks are an extension point.** The six that ship - `prestige`, `rebirth`, `rank`, `blocks`,
`playtime`, `pickaxe-level` - are registered the same way any plugin registers its own, so a
`type:` this file has never heard of is perfectly valid as long as something registers it. Until
then those entries sit idle rather than being thrown away, and they start working the moment the
track appears. Values are `BigDecimal`, so a track may measure a currency at OP scale.

See [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API) for the interfaces
and a worked example.

---

## See also

- [_milestones.yml_](https://github.com/Drawethree/X-Prison/wiki/milestones.yml) — the full default file
- [Prestiges](https://github.com/Drawethree/X-Prison/wiki/Prestiges)
- [Rebirths](https://github.com/Drawethree/X-Prison/wiki/Rebirths)
- [Pickaxe Levels](https://github.com/Drawethree/X-Prison/wiki/Pickaxe-Levels)
- [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API) — the Milestones API and its event
