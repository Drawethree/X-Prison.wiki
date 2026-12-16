# FAQ & Troubleshooting

---

## General

**Q: What Minecraft versions are supported?**

X-Prison supports Paper and Spigot from version **1.13 to the latest release**. Folia is not
currently supported.

---

**Q: What are the required dependencies?**

| Dependency | Where to get it |
|-----------|----------------|
| WorldEdit | [EngineHub](https://enginehub.org/worldedit/) |
| WorldGuard | [EngineHub](https://enginehub.org/worldguard/) |
| helper | [lucko CI](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar) |

X-Prison stores every currency itself, money included, so no economy plugin is required. Install
**Vault** (plus a provider such as EssentialsX or CMI) only if you want a currency shared with other
plugins through the [Vault Economy Hook](https://github.com/Drawethree/X-Prison/wiki/Vault-Economy-Hook).

---

**Q: The plugin shows red in the plugins list and fails to load.**

Check the console for errors. The most common causes are:
1. A missing or outdated dependency — ensure WorldEdit, WorldGuard and helper are present and up-to-date.
2. An unknown `database_type` in `config.yml` — only `h2`, `sqlite` and `mysql` are accepted.
3. Java version below 17 — check your server's Java version with `java -version`.

---

**Q: I have a MySQL error on startup.**

Verify that your database credentials in `config.yml` are correct and that the MySQL server is reachable from your Minecraft server. Check host, port, database name, username, and password. After fixing, restart the server — do not use `/reload`.

---

**Q: The console shows "DATABASE HAS STOPPED ACCEPTING WRITES".**

Your H2 database has entered a state where it rejects every write while still answering reads, so the server looks healthy but nothing is being saved. **Restart the server** — that is the only way to resume saving player data, and the state clears completely on restart. Any progress made after the banner appeared is lost.

Then find the cause: check free disk space first (a host running out of disk mid-write is the most common trigger), and scroll up in the log to the **first** database error. That earlier error is the real cause; the banner is only its aftermath. If you run a large network, consider switching `database_type` to `mysql` in `config.yml`.

X-Prison prints this banner once and then suppresses the repeats, with a short reminder every 200 discarded saves, so it will not drown your log.

---

**Q: A module shows as "Skipped" in the startup summary, or didn't load.**

As of **2026.2.3.2**, a misconfigured module no longer takes the whole plugin down — it is disabled and listed on a `Skipped` line in the startup banner, while every other module loads normally. Scroll up in the console: X-Prison logs a clear `[X-Prison]` error naming the module and what went wrong. Fix that module's config, then restart (or `/xprison reload <module>`).

---

**Q: I made a typo in a config value — will it crash my server?**

No. X-Prison now parses config values leniently: an invalid or unsupported value (for example a bad entry in `supported-pickaxes`) is skipped with a warning naming exactly what was ignored, and the server keeps booting. Only genuinely critical failures (such as the database being unreachable) disable the plugin, and they do so cleanly with one clear error message rather than a half-started state.

---

**Q: The `/xprison reload` console output looks different now.**

`/xprison reload` prints a single concise summary (e.g. `15/15 modules reloaded`, `11/11 addons reloaded` and how long it took) instead of many per-module lines. Each module reloads in isolation, so if one has a bad config it's reported by name while the rest still reload. Set `debug-mode: true` in `config.yml` to bring back the full per-module detail.

**Q: Does `/xprison reload` reload my addons too?**

Since **2026.3.10.0**, yes. Every enabled addon is reloaded right after the core modules, `/xprison reload <Addon>` reloads a single addon, and shift-clicking an addon in the Addons Manager (`/xprison` → Addons Manager) does the same. Addons opt in through the `XPrisonAddon#onReload()` hook, so update to the addon versions listed in the 2026.3.10.0 changelog entry — older addon builds still load fine but are skipped by the reload. Enchant addons need no update: the enchants module already re-reads every registered enchant's JSON.

---

## Enchants & Mining

**Q: Pickaxes cannot break ANY block outside my mines - even a plain vanilla diamond pickaxe. Disabling X-Prison fixes it.**

Fixed in **2026.3.7.1**. Before that release, X-Prison treated every pickaxe of a material listed
under `supported-pickaxes` in `config.yml` as a prison pickaxe, and cancelled the break whenever the
block sat outside a WorldGuard region flagged `upc-enchants allow`. That caught brand-new vanilla
pickaxes too, so survival, plot and build worlds became unmineable.

From 2026.3.7.1 only a real X-Prison pickaxe (one that has been enchanted or has picked up its
identity tag) is held back outside a flagged region. A vanilla pickaxe always breaks blocks.

If you are on an older build, the workaround is a **real** region - `/rg define`, never `__global__`,
which WorldGuard does not include in region lookups:

```
/rg define outside      (select the area with WorldEdit first)
/rg flag outside upc-enchants allow
```

Be aware that this also lets enchants proc there.

---

**Q: I run a multi-world server. How do I stop X-Prison touching my survival / plot / hub world entirely?**

Add the world to `disabled-worlds` in **`config.yml`** (since **2026.3.7.1**):

```yaml
disabled-worlds:
  - survival
  - plots
```

In those worlds X-Prison behaves as if it were not installed: vanilla pickaxes break blocks and drop
normally, no enchant triggers, no blocks are credited, nothing is auto-sold, no pickaxe XP, no mining
stats and no quest / battle pass / milestone progress. Names are case-insensitive.

Do not confuse this with `disabled-worlds` in **`enchants.yml`**, which is narrower - it only switches
*enchants* off while the rest of the plugin keeps counting blocks and paying out.

---

**Q: Blocks are not breaking when I mine with a pickaxe that has AoE enchants (Explosive, Nuke, Layer).**

AoE enchants and other custom effects only trigger inside WorldGuard regions whose name starts with `mine`. Verify that:
1. Your mine's WorldGuard region name begins with `mine` (X-Prison sets this automatically when you create a mine with `/mines create`).
2. The player has build permission inside the region.

---

**Q: The enchant menu is not opening when I right-click with my pickaxe.**

Check `enchants.yml` → `open-enchant-menu-action`. The default is `RIGHT_CLICK_AIR,RIGHT_CLICK_BLOCK`. You can add or change actions: `LEFT_CLICK_BLOCK`, `LEFT_CLICK_AIR`, `RIGHT_CLICK_AIR`, `RIGHT_CLICK_BLOCK`, `PHYSICAL`.

---

**Q: Players are losing their pickaxe when they die.**

Set `keep-pickaxes-on-death: true` in `enchants.yml`. This is enabled by default; check if it was accidentally changed.

---

**Q: My console logs `Duplicated pickaxe detected: <player> holds the same pickaxe (...) in slots X and Y`.**

That player carries two copies of the same pickaxe. Since **2026.3.1.1** every pickaxe has a permanent identity tag, and two stacks sharing one tag can only come from a duplicate created **before** that update (switching hotbar slots while a delayed area enchant was resolving).

X-Prison never deletes anything on its own — decide yourself which copy to keep (normally the one with the higher blocks/exp) and remove the other. New duplicates can no longer be created.

---

**Q: An enchant shows 100% activation chance but does not seem to fire on every block.**

Blocks destroyed *by* an enchant are not player breaks, so they never trigger enchants again — otherwise one proc would cascade into thousands. An enchant that clears a large area therefore procs far less often than blocks disappear. On packet ("virtual") mines this is more visible: digging a block the mine plugin has already removed produces no break event at all.

Check the enchant's prestige **activation counter** in its menu — if it rises by one per block you personally break, the enchant is working as configured.

---

**Q: The enchant prestige progress always shows 0 activations.**

This was a bug fixed in **2026.2.2.0-BETA**. Update to the latest version.

---

**Q: Do enchants work at the X-PrivateMines AFK Block?**

Yes. Every block the [AFK Block](https://github.com/Drawethree/X-PrivateMines/wiki/AFK-Block)
(X-PrivateMines 2026.4.2.0+) mines is a normal block break for X-Prison: enchants proc, autosell
sells, and pickaxe exp, quests and mining stats count. Area enchants (Explosive, Layer, Nuke...) clear
blocks of an invisible copy of the mine, so they pay as much as they would in that mine. Requires
X-Prison 2026.3.0.0 or newer; Nuke and other whole-mine enchants need 2026.3.1.0 or newer.

Add-on enchants that read or break blocks need [virtual-block support](Creating-Custom-Enchants#supporting-packet-based-virtual-mines),
the same as for packet mines. If an add-on enchant does nothing at the AFK Block, it is missing that
support.

---

## Blocks & Lucky Blocks

**Q: My custom Lucky Blocks disappear after a restart — only `SPONGE` is left.**

This was a bug fixed in **2026.2.3.2**. Editing `blocks.yml` while the server was running could get overwritten on shutdown by a stale copy. Update to the latest version; after that, Lucky Blocks you add are kept across restarts. Lucky Blocks live in the `lucky-blocks` section of `blocks.yml` (not `block-rewards.yml`).

---

**Q: One of my Lucky Blocks isn't working.**

Use the exact **Bukkit material name** (e.g. `DIAMOND_BLOCK`, not `DIAMONDBLOCK`). An invalid or version-unsupported name is now skipped with a clear console warning and no longer breaks your other Lucky Blocks — check the console for the warning naming the bad entry. See the [Blocks](https://github.com/Drawethree/X-Prison/wiki/Blocks) page for the config format.

---

## Economy & Currencies

**Q: The auto-sell system is not working.**

Check that:
1. The `autosell` module is enabled in `config.yml`.
2. The player has the `xprison.autosell.toggle` permission and has auto-sell turned on (`/autosell`).
3. Sell prices are configured for the mine region the player is in (`/sellprice editor <region>`).

If **UltraBackpacks** is installed, X-Prison defers to it for auto-sell and disables its own system.

---

**Q: Does X-Prison have its own scoreboard?**

No. X-Prison provides extensive [PlaceholderAPI placeholders](https://github.com/Drawethree/X-Prison/wiki/Placeholders) for every module. Use a dedicated scoreboard plugin (e.g. FeatherBoard, TAB) and reference the placeholders there.

---

## Text Formatting

**Q: How do I use colors in messages and item names?**

X-Prison uses [MiniMessage](https://docs.advntr.net/minimessage/format.html) format by default. Examples:

| Effect | Format |
|--------|--------|
| Named color | `<red>`, `<gold>`, `<green>` |
| Hex color | `<#FF5500>` |
| Gradient | `<gradient:#FF0000:#0000FF>text</gradient>` |
| Bold | `<bold>`, `</bold>` |
| Reset | `<reset>` |

**These work on every server.** On Paper they are rendered with the server's Adventure
library. On Spigot and CraftBukkit X-Prison automatically renders them down to classic colour codes —
colours, gradients, hex and formatting all still display, and you do not need to change your configs.
Only hover and click text cannot be shown on Spigot, because the server has no way to send them.

The `use-minimessage: true` setting in `config.yml` is on by default and normally should be left
alone. Setting it to `false` forces the classic colour-code renderer even on Paper, which is only
useful if a proxy or client-side mod mangles the modern chat format.

---

## Performance

**Q: How does X-Prison perform under heavy load?**

X-Prison uses asynchronous database operations via HikariCP and is designed to handle large player counts. It has been tested with 200+ players mining simultaneously at 19.75–20.00 TPS with minimal CPU impact.

---

## Support

If your issue is not listed here, please:
1. Check the [Discord server](https://discord.gg/ZeSkmEC6mG) for recent answers in the support channels.
2. Open a ticket on Discord for direct support.
3. Report confirmed bugs on [GitHub Issues](https://github.com/Drawethree/X-Prison/issues).

When reporting a bug, the quickest thing you can do is run **`/xprison logs dump`** and attach the zip
it produces. It contains X-Prison's own log, the errors-only log, and a copy of your `config.yml` with
the database credentials removed — which is everything normally asked for in the first reply.

Failing that, attach `plugins/X-Prison/logs/errors/errors.log`, or include your **server version**,
**X-Prison version**, and the **full console error** (use a paste site). See the
[Logging](https://github.com/Drawethree/X-Prison/wiki/Logging) page for details.
