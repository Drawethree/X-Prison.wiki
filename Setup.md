# Setup Guide

---

## Requirements

| Requirement | Notes |
|-------------|-------|
| **Java 17+** | Required |
| **Paper or Spigot** | 1.13 – latest. Every config string is MiniMessage; on Paper/Folia it renders natively, on Spigot it is downsampled to classic colour codes (gradients and hex keep working, only hover and click text cannot show). |
| **WorldEdit** | Required by WorldGuard |
| **WorldGuard** | Required for mines and auto-sell regions |
| **Vault** | Optional - only needed if a currency should live in a Vault economy (see [Vault Economy Hook](https://github.com/Drawethree/X-Prison/wiki/Vault-Economy-Hook)) |
| **helper library** | Lightweight runtime library — download below |

Download the **helper** library from the [lucko CI server](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar). It is just a library and has no commands or configuration of its own.

Out of the box every currency, money included, is stored by X-Prison itself. Only hook a currency up to Vault, ExcellentEconomy or PlayerPoints if another plugin must see the same balance.

---

## Installation

1. Download the latest `X-Prison-*.jar` from your purchase platform.
2. Place the jar in your server's `/plugins` folder alongside `helper.jar`, `WorldEdit.jar`, `WorldGuard.jar`, and `Vault.jar`.
3. Restart your server (do not use `/reload`).
4. Log in as an operator — you will see a prompt to run `/xprison setup`.
5. Run `/xprison setup` to open the **in-game setup wizard**. It guides you through:
   - Choosing a database type (H2, SQLite, or MySQL) and entering credentials
   - Enabling or disabling modules
6. Click **Finish** in the wizard. A checklist of next steps will appear in chat.
7. Restart the server after changing the database type so the new connection is picked up.

> **Tip:** `/xprison health-check` gives a quick status report — database connection, pickaxe config, module states, and more — and `/xprison lint` checks the configuration itself for mistakes (enchants sharing a slot, a currency that does not exist, mine percentages that do not add up).

---

## First-Time Configuration

After the first start, X-Prison generates all configuration files under `/plugins/X-Prison/`. Work through each section below.

### 1. Enable or disable modules

Open `config.yml` and review the `modules:` section. Set any module to `false` if you want to use an external plugin for that feature instead.

### 2. Create your mines

```
/mines tool          → gives you the selection wand
```

Select two corner blocks of your mine region, then:

```
/mines create <name>    → creates the mine from your selection
/mines addblock <name>  → add the block you are holding to the mine's block list
/mines panel <name>     → opens the mine setup GUI (reset type, percentage, timer, etc.)
/mines settp <name>     → set the teleport destination for this mine
```

Each mine automatically gets a WorldGuard region with the `upc-enchants` and `mine-bombs` flags set to `ALLOW`. Enchants only trigger - and X-Prison pickaxes only break blocks - inside a region carrying `upc-enchants: ALLOW`; a plain vanilla pickaxe works everywhere. To keep X-Prison out of a world entirely (survival, plots), list it under `disabled-worlds` in `config.yml`.

### 3. Set sell prices

Stand in a mine's WorldGuard region, hold the block you want to price, then:

```
/sellprice <price> <mine>     → set a per-block sell price for this mine
/sellprice editor <region>    → open the sell price editor GUI for a region
```

### 4. Configure ranks and prestiges

Edit `ranks.yml` and `prestiges.yml` to set up your progression tiers. Each rank and prestige entry defines the required money, commands to run on completion, and optional broadcast messages.

### 5. Configure currencies

Open `currencies.yml`. Each currency entry has a display name, prefix, suffix, formatting options, and starting balance. The default setup includes Tokens and Gems.

### 6. Configure enchants

Enchant settings live in `plugins/X-Prison/enchants/`. Each enchant is a separate JSON file. See the [Default Enchant Configs](https://github.com/Drawethree/X-Prison/wiki) pages for the full list of options per enchant.

The `enchants.yml` file controls the enchant menu appearance, pickaxe lore format, and the first-join pickaxe.

### 7. Give players a starting pickaxe

The plugin can automatically give a configured pickaxe on first join:

```yaml
# enchants.yml
first-join-pickaxe:
  enabled: true
  name: '<gray>[<gradient:#FFD700:#FFA500><bold>STARTER PICKAXE</bold></gradient><gray>]'
  material: DIAMOND_PICKAXE
  enchants:
    - efficiency 10
    - unbreaking 10
    - fortune 10
```

Or give one manually: `/givefirstjoinpickaxe <player>`

### 8. (Optional) Configure Auto-Miner

Create a WorldGuard region for your auto-miner area, then set its name in `autominer.yml`. Use `/adminautominer give <player> <amount> HOURS` to give time to players.

### 9. (Optional) Configure multipliers

Rank-based multipliers use permission nodes: `xprison.multiplier.<rank_name>`. Add these permissions to your LuckPerms groups or equivalent. Admins can set temporary global or player multipliers with `/gmulti` and `/pmulti`.

---

## Reloading the Plugin

```
/xprison reload             → reload all modules, then all enabled addons
/xprison reload <module>    → reload a specific module (e.g. enchants, mines, ranks)
/xprison reload <addon>     → reload a specific addon (e.g. Pets, Casino, BlackMarket)
```

Do not use Bukkit's `/reload` — it can cause database connection leaks.

---

## Troubleshooting

See the [FAQ page](https://github.com/Drawethree/X-Prison/wiki/Frequently-Asked-Questions---Troubleshooting) for common issues.

If you still need help, join the [Discord server](https://discord.gg/ZeSkmEC6mG) and open a support ticket.
