# FAQ & Troubleshooting

---

## General

**Q: What Minecraft versions are supported?**

X-Prison supports Paper and Folia from version **1.13 to the latest release**. Spigot may work but is not officially tested or supported.

---

**Q: What are the required dependencies?**

| Dependency | Where to get it |
|-----------|----------------|
| WorldEdit | [EngineHub](https://enginehub.org/worldedit/) |
| WorldGuard | [EngineHub](https://enginehub.org/worldguard/) |
| Vault | [SpigotMC](https://www.spigotmc.org/resources/vault.34315/) |
| helper | [lucko CI](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar) |

You also need a **Vault economy provider** such as EssentialsX or CMI, otherwise money-related features will not work.

---

**Q: The plugin shows red in the plugins list and fails to load.**

Check the console for errors. The most common causes are:
1. A missing or outdated dependency — ensure all four dependencies above are present and up-to-date.
2. No Vault economy provider — install EssentialsX or another economy plugin.
3. Java version below 17 — check your server's Java version with `java -version`.

---

**Q: I have a MySQL error on startup.**

Verify that your database credentials in `config.yml` are correct and that the MySQL server is reachable from your Minecraft server. Check host, port, database name, username, and password. After fixing, restart the server — do not use `/reload`.

---

## Enchants & Mining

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

**Q: The enchant prestige progress always shows 0 activations.**

This was a bug fixed in **2026.2.2.0-BETA**. Update to the latest version.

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

The `use-minimessage: true` setting in `config.yml` must remain enabled (it is on by default).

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

When reporting a bug, always include your **server version**, **X-Prison version**, and the **full console error** (use a paste site).
