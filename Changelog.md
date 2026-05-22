# X-Prison Changelog

---

## 2026.2.2.1-BETA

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
