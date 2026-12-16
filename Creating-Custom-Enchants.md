# Creating Custom Enchants

X-Prison supports two types of custom enchantments:

- **JSON template enchants** — no Java required. Copy a template JSON, configure it, and it works out of the box. Suitable for most use cases.
- **Java addon enchants** — full control via the Developer API. Requires Java knowledge and a separate plugin.

---

## Option 1: JSON Template Enchants (No Code Required)

X-Prison ships with two template files you can copy and rename:

| Template | Use for |
|----------|---------|
| `custom-enchant.json` | Enchants that run console/player commands on activation |
| `custom-currency-enchant.json` | Enchants that give a currency amount on activation |

**Steps:**

1. Copy `plugins/X-Prison/enchants/custom-enchant.json` (or `custom-currency-enchant.json`).
   `custom-currency-enchant.json` is only created on a fresh install (since 2026.3.15.3). On an older server, copy it from the [custom-currency-enchant.json](https://github.com/Drawethree/X-Prison/wiki/custom-currency-enchant.json) wiki page.
2. Rename the copy to something unique, e.g. `myenchant.json`.
3. Edit the JSON — at minimum change `id` (must be unique), `rawName`, `name`, and the `commands` or `currencyToGive`/`amountToGive` fields.
4. Reload the enchants module: `/xprison reload enchants`.

See the [custom-enchant.json](https://github.com/Drawethree/X-Prison/wiki/custom-enchant.json) and [custom-currency-enchant.json](https://github.com/Drawethree/X-Prison/wiki/custom-currency-enchant.json) wiki pages for the full list of configurable fields.

---

## Option 2: Java Addon Enchants

For enchants that need custom logic (teleporting the player, potion effects, particles, anything
the templates cannot express), write a small Java class and ship it as an **X-Prison addon** - a
jar dropped into `plugins/X-Prison/addons/`. A regular Bukkit plugin that depends on X-Prison works
the same way; the only difference is where the file goes and how it is enabled.

### Requirements

- Java 17+
- `X-PrisonAPI` on your compile classpath, `provided` scope (see [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API))
- Basic Spigot/Paper plugin development knowledge

### 1. Create your enchant class

Every enchant extends `XPrisonEnchantmentBase`. It is constructed from its JSON file, and the base
class parses all the shared fields (`id`, `rawName`, `name`, `maxLevel`, `initialCost`,
`increaseCostBy`, `currency`, `prestige`, `refund`, `gui`). You add the interfaces that describe
what the enchant does and read your own fields in `loadCustomProperties`:

```java
import com.google.gson.JsonObject;
import dev.drawethree.xprison.api.enchants.model.BlockBreakEnchant;
import dev.drawethree.xprison.api.enchants.model.ChanceBasedEnchant;
import dev.drawethree.xprison.api.enchants.model.RequiresPickaxeLevel;
import dev.drawethree.xprison.api.enchants.model.XPrisonEnchantmentBase;
import dev.drawethree.xprison.api.utils.JsonUtils;
import org.bukkit.event.block.BlockBreakEvent;

import java.io.File;

public final class MyEnchant extends XPrisonEnchantmentBase
        implements BlockBreakEnchant, ChanceBasedEnchant, RequiresPickaxeLevel {

    private double chance;
    private int requiredPickaxeLevel;

    public MyEnchant(File configFile) {
        super(configFile);
    }

    @Override
    protected void loadCustomProperties(JsonObject config) {
        this.chance = JsonUtils.getOptionalDouble(config, "chance", 0.01);
        this.requiredPickaxeLevel = JsonUtils.getOptionalInt(config, "pickaxeLevelRequired", 1);
    }

    @Override
    public double getChanceToTrigger(int level) {
        return this.chance * level;
    }

    @Override
    public int getRequiredPickaxeLevel() {
        return this.requiredPickaxeLevel;
    }

    @Override
    public void onBlockBreak(BlockBreakEvent event, int level) {
        // X-Prison has already rolled getChanceToTrigger(level) for you - this is a proc
        event.getPlayer().sendMessage("My Enchant procced at level " + level + "!");
    }

    @Override
    public String getAuthor() {
        return "YourName";
    }

    @Override
    public void unload() {
        // release anything you created in loadCustomProperties
    }
}
```

| Implement | When |
|-----------|------|
| `BlockBreakEnchant` | The enchant reacts to blocks being mined. `onBlockBreak` runs for every block a pickaxe carrying it breaks inside an enchant-enabled region. |
| `ChanceBasedEnchant` | The enchant should proc only sometimes. Return the chance for a level; X-Prison rolls it, fires `XPrisonEnchantPreTriggerEvent`, and only then calls `onBlockBreak`. |
| `EquipabbleEnchantment` | The enchant is passive - potion effects, flight, speed. `onEquip` / `onUnequip(Player, ItemStack, int level)` fire when the pickaxe is picked up or put away. |
| `RequiresPickaxeLevel` | The enchant should be locked in the menu until the pickaxe reaches a level. |

Two subclasses save most of the work for the common shapes: `CommandRewardEnchantBase` is a
chance enchant that runs weighted console commands from the JSON (the Key Finder family), and
`AreaBreakEnchant` breaks many blocks at once - see [Area Enchants](#area-enchants-areabreakenchant)
below.

### 2. Create the JSON config file

Ship a default JSON inside your jar and copy it to your addon's data folder on first start. At
minimum it needs the shared fields; anything else is yours to read in `loadCustomProperties`:

```json
{
  "id": 500,
  "rawName": "myenchant",
  "name": "<aqua>My Enchant</aqua>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 100,
  "initialCost": 1000,
  "currency": "TOKENS",
  "chance": 0.01,
  "pickaxeLevelRequired": 1,
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 35,
    "guiPage": 1,
    "percentage": 40.0
  },
  "gui": {
    "name": "<aqua>My Enchant</aqua>",
    "material": "BOOK",
    "customModelData": 0,
    "slot": 35,
    "page": 1,
    "description": [
      "<gray>This is my custom enchant.</gray>"
    ]
  }
}
```

The `gui` block also takes optional `"itemModel"` and `"tooltipStyle"` keys for resource-pack
icons on 1.21.3+ servers - see [Item Models & Tooltips](Item-Models-and-Tooltips).

`id` must be unique across every enchant on the server, bundled and add-on alike. The built-in
enchants use ids up to 30 (the two templates ship as 998 and 999) and the official addon enchants
sit between 100 and 1199, so pick something above 2000 for your own.

### 3. Load, register and unregister

As an addon, implement `XPrisonAddon`. Copy the default JSON if it is missing, let
`EnchantJsonUpdater` merge any keys a newer build of your addon adds, then construct, `load()` and
register:

```java
import dev.drawethree.xprison.api.XPrisonAPI;
import dev.drawethree.xprison.api.addons.XPrisonAddon;
import dev.drawethree.xprison.api.addons.XPrisonAddonContext;
import dev.drawethree.xprison.api.utils.EnchantJsonUpdater;

public final class MyAddon implements XPrisonAddon {

    private XPrisonAPI api;
    private MyEnchant enchant;

    @Override
    public void onEnable(XPrisonAddonContext context) {
        this.api = context.getAPI();

        File file = new File(context.getDataFolder(), "myenchant.json");
        copyDefaultIfMissing(file, "/myenchant.json");
        EnchantJsonUpdater.update(file, MyAddon.class.getResourceAsStream("/myenchant.json"));

        this.enchant = new MyEnchant(file);
        this.enchant.load();
        this.api.getEnchantsApi().registerEnchant(this.enchant);
    }

    @Override
    public void onDisable() {
        if (this.enchant != null) {
            this.enchant.unload();
            this.api.getEnchantsApi().unregisterEnchant(this.enchant);
        }
    }
}
```

`copyDefaultIfMissing` is a plain resource copy (`Files.copy(getResourceAsStream(...), file)`
when the file does not exist). The same three calls - construct, `load()`, `registerEnchant` - work
from a normal plugin's `onEnable`, with `XPrisonAPI.getInstance()` in place of the context.

### 4. Declare the addon

Addons are identified by manifest keys in the jar, not by a `plugin.yml`:

```
X-Prison-Addon-Class: com.example.MyAddon
X-Prison-Addon-Name: MyEnchant
X-Prison-Addon-Version: 1.0.0
X-Prison-Addon-Author: YourName
```

Drop the jar into `plugins/X-Prison/addons/` and restart. The full manifest, load order and the
`XPrisonAddonContext` API are on the [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API#building-an-addon-xprisonaddoncontext)
page. A regular plugin instead declares `depend: [X-Prison]` in its `plugin.yml`.

---
## JSON Config Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | Unique enchant ID — must not conflict with existing enchants |
| `rawName` | string | Internal name used in commands (lowercase, no spaces) |
| `name` | string | Display name (supports MiniMessage) |
| `enabled` | boolean | Whether the enchant is active |
| `maxLevel` | int | Maximum purchasable level |
| `initialCost` | number | Cost of level 1 |
| `increaseCostBy` | number or expression | How cost increases per level (`baseCost` and `level` variables available) |
| `currency` | string | Currency name used to purchase this enchant |
| `chance` | double | Base activation chance (used by built-in logic) |
| `pickaxeLevelRequired` | int | Pickaxe level required to unlock |
| `prestige.enabled` | boolean | Enable the prestige system for this enchant |
| `prestige.maxPrestige` | int | Maximum number of times the enchant can be prestiged |
| `prestige.requiredActivationsFormula` | expression | Math expression for required activations; `prestige` variable is current tier |
| `prestige.multiplierPerPrestige` | double | Reward multiplier bonus added per prestige tier |
| `refund.enabled` | boolean | Allow this enchant to be refunded |
| `refund.percentage` | double | Percentage of cost returned on refund |

**Formula functions.** Every formula (`increaseCostBy`, `amountToGive`, chance formulas,
`requiredActivationsFormula`, and the formulas in other configs such as pickaxe level curves) supports
`+ - * / ^ %`, the built-ins `pow`, `floor`, `ceil`, `abs`, `sqrt`, `cbrt`, `log`, `log10`, `log2`,
`exp`, `signum`, `sin`/`cos`/`tan`, and, since 2026.3.16.3, `max(a, b)` and `min(a, b)`.
Example: `"amountToGive": "max(1, floor(level / 30))"`.
| `refund.guiSlot` | int | Inventory slot in the disenchant GUI |
| `refund.guiPage` | int | Page of the disenchant GUI (1-based, optional, defaults to `1`) |
| `gui.material` | string | Bukkit material name for the GUI item |
| `gui.slot` | int | Inventory slot in the enchant GUI |
| `gui.page` | int | Page of the enchant GUI (1-based, optional, defaults to `1`) |
| `gui.description` | string[] | Lore lines (supports MiniMessage) |

### Slots, pages and overflow

**Since X-Prison 2026.3.3.0.** The enchant and disenchant menus are paginated, so there is no
longer a limit on how many enchants a currency can have.

- `gui.slot` is the slot the enchant *asks* for, and `gui.page` is the page it asks for. Leave
  `page` out and the enchant lands on page 1 — exactly the behaviour of older versions.
- Which slots are usable is set per menu by `enchant_slots` in `enchants.yml` (by default the
  middle four rows, slots 9-44).
- If an enchant cannot get the slot it asked for — because another enchant already claimed it, or
  because the slot is not in `enchant_slots` — it is **moved to the next free slot** instead, and
  pushed onto a later page if the current one is full. Nothing is ever hidden or dropped, and an
  impossible slot can no longer stop the menu from opening.
- When two enchants want the same slot, **the one with the lower `id` keeps it** and the other
  moves. This is stable across restarts, so your layout will not shuffle.

The page arrows are configured per menu as `previous_page` and `next_page` in `enchants.yml`, and
only appear once there is more than one page.

Area enchants additionally accept `removeBlocks`, `eventStrategy`, `maxBlocks`,
`countBlocksBroken`, `currencyToGive` and `message` — see
[Shared area-enchant settings](Enchants#shared-area-enchant-settings).

---

## Area Enchants: `AreaBreakEnchant`

**Since X-Prison 2026.3.0.4 / X-PrisonAPI 1.9.**

If your enchant breaks **more than one block at a time** (an explosion, a layer, a beam, a tunnel,
a whole-mine nuke), do **not** break them yourself — extend `AreaBreakEnchant` instead.

Breaking a set of blocks correctly on a prison server is far more than clearing them: drops have to
be given or auto-sold at the right Fortune multiple, earnings prestige-scaled and paid into the
right currency, the mine's reset counter advanced, the pickaxe credited with blocks and XP,
quests / battle pass / lucky blocks progressed, protection plugins allowed to veto individual
blocks — and all of it has to behave identically on a normal world mine and on a packet-based
(virtual) mine where the blocks never exist server-side.

`AreaBreakEnchant` does all of that. You supply only **which blocks to affect**.

### Minimal implementation

```java
public final class SphereEnchant extends AreaBreakEnchant {

    private int radius;

    public SphereEnchant(File configFile) {
        super(configFile);
    }

    @Override
    protected void loadAreaProperties(JsonObject config) {
        this.radius = JsonUtils.getOptionalInt(config, "radius", 2);
    }

    @Override
    protected List<Block> selectTargets(Player player, Block origin, AreaBounds region, int level) {
        List<Block> blocks = new ArrayList<>();
        for (int x = -radius; x <= radius; x++)
            for (int y = -radius; y <= radius; y++)
                for (int z = -radius; z <= radius; z++)
                    blocks.add(origin.getRelative(x, y, z));
        return blocks;
    }

    @Override
    public String getAuthor() {
        return "You";
    }
}
```

That's the whole enchant. Everything else — drops, auto-sell, Fortune, prestige scaling, currency
payout, the proc message, mine accounting, pickaxe progression and packet-mine support — is handled
by the shared pipeline.

### What you get for free

- **Target filtering.** Blocks outside the enchant-enabled region, blocks that are already air (and
  not backed by a virtual block), the origin block itself, and anything beyond the configured
  `maxBlocks` cap are all discarded before a single block is touched.
- **Shared configuration**, parsed straight out of your JSON: `chance`, `removeBlocks`,
  `eventStrategy` (or legacy `useEvents`), `maxBlocks`, `countBlocksBroken`, `currencyToGive` and
  `message`.
- **Packet-mine support.** No `VirtualBlockProviders` code needed — the pipeline resolves virtual
  blocks for pricing, drops and removal on your behalf.

### Hooks worth knowing

| Override | When to use it |
|----------|----------------|
| `loadAreaProperties(JsonObject)` | Read your own settings (radius, depth, timings). Called after the shared settings load. Do **not** override `loadCustomProperties` — it is `final`. |
| `selectTargets(player, origin, region, level)` | **Required.** Return the candidate blocks. `region` may be `null` if no enchant region applies. |
| `breaksEntireRegion()` | Return `true` if the enchant clears the whole mine. On a packet mine this switches to a bulk path that answers from the mine's block census in O(distinct block types) — no per-block world access at all. |
| `defaultEventStrategy()` | Change the fallback strategy when the config specifies none (default `PER_BLOCK`). |
| `dispatchWithEffect(...)` | Run an animation and resolve the break later (used by the Animated Enchants packs). |
| `onBreakStart` / `onBreakComplete` | Sounds, particles, extra effects. |

### Performance

The dominant cost of an area enchant is **announcing** the break, not clearing it. See
[`eventStrategy`](Enchants#shared-area-enchant-settings): `PER_BLOCK` costs one Bukkit event per
block and is the only mode third-party plugins understand; `AGGREGATE` is one event per proc;
`NONE` is free.

If your enchant covers a whole region, override `breaksEntireRegion()` — a reward-only whole-mine
enchant went from ~10 ms per proc to ~0.002 ms with it.

---

## Supporting Packet-Based (Virtual) Mines

Since **X-Prison 2026.3.0.0**, a mine can be **packet-based**: the ore exists only on players'
clients and in an in-memory store, and the real block at that location is **air**. (This is what
X-PrivateMines' *Packet Mines* mode uses — see its wiki for the concept.)

X-PrivateMines' [AFK Block](https://github.com/Drawethree/X-PrivateMines/wiki/AFK-Block)
(2026.4.2.0+) works the same way, whichever mine mode the server uses: the blocks it mines are
virtual, and the real blocks there are air. An enchant that supports packet mines works at the AFK
Block too.

> **Extending `AreaBreakEnchant`? Skip this section.** Packet mines are handled for you — the
> pipeline resolves virtual blocks for pricing, drops and removal automatically.

Whether your enchant needs any changes depends on what it does:

- **Player-only enchants work unchanged.** If your `onBlockBreak` only uses `event.getPlayer()`
  (currency finders, boosters, salary, key/voucher givers, sounds/commands…), packet mines are
  invisible to you — do nothing.
- **Enchants that read or break blocks must be made virtual-aware.** If you read
  `block.getType()`, scan neighbouring world blocks, or call `block.setType(AIR)`, then inside a
  packet mine those blocks look like **air** — your enchant would silently do nothing (or place
  real blocks into a packet-only region).

### The virtual-blocks API

X-Prison exposes `dev.drawethree.xprison.api.virtualblocks.VirtualBlockProviders`:

| Call | Use |
|------|-----|
| `VirtualBlockProviders.hasProviderBlockAt(location)` | **Presence** — is there a virtual block here? (use this in place of `!getType().isAir()` when scanning) |
| `VirtualBlockProviders.captureAndOpen(blocks)` | Open a try-with-resources snapshot so block **types** keep resolving after removal (for pricing / drops) |
| `XPrisonAPI.getInstance().getBlocksApi().getMineBlockFactory().fromBlock(block)` | Resolve a block's **type** (real or virtual) |
| `VirtualBlockProviders.breakBlocks(player, locations)` | **Remove** virtual blocks (store + client visuals) — use instead of `setType(AIR)` |

### Stay compatible with older cores

Guard the API behind a class-presence check so your addon still loads on X-Prison builds without
it (the virtual logic simply becomes a no-op):

```java
final class VirtualBlocks {
    private static final boolean AVAILABLE = detect();
    private static boolean detect() {
        try { Class.forName("dev.drawethree.xprison.api.virtualblocks.VirtualBlockProviders"); return true; }
        catch (ClassNotFoundException e) { return false; }
    }
    static boolean hasVirtualBlock(org.bukkit.Location loc) {
        return AVAILABLE && dev.drawethree.xprison.api.virtualblocks.VirtualBlockProviders.hasProviderBlockAt(loc);
    }
    static int breakBlocks(org.bukkit.entity.Player cause, java.util.Collection<org.bukkit.Location> locs) {
        return AVAILABLE ? dev.drawethree.xprison.api.virtualblocks.VirtualBlockProviders.breakBlocks(cause, locs) : 0;
    }
}
```

Then, in a block-scanning enchant, accept air positions that are virtual and remove them through the
API instead of `setType`:

```java
if (block.getType().isAir()) {
    if (!VirtualBlocks.hasVirtualBlock(block.getLocation())) continue; // truly empty
    virtualToBreak.add(block.getLocation()); // remove via breakBlocks() at the end
} else {
    block.setType(Material.AIR); // real block, as before
}
```

X-Prison's own area enchants (Explosive, Layer, Nuke, Laser Beam) and the official addon enchants
(Drill, ClusterBomb, LuckyBlock, Animated Enchants) follow exactly this pattern.
