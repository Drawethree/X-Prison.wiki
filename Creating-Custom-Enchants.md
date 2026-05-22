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
2. Rename the copy to something unique, e.g. `myenchant.json`.
3. Edit the JSON — at minimum change `id` (must be unique), `rawName`, `name`, and the `commands` or `currencyToGive`/`amountToGive` fields.
4. Reload the enchants module: `/xprison reload enchants`.

See the [custom-enchant.json](https://github.com/Drawethree/X-Prison/wiki/custom-enchant.json) and [custom-currency-enchant.json](https://github.com/Drawethree/X-Prison/wiki/custom-currency-enchant.json) wiki pages for the full list of configurable fields.

---

## Option 2: Java Addon Enchants

For enchants that need custom logic (e.g. teleporting the player, applying potion effects, playing sounds), create a separate plugin that hooks into X-Prison via the API.

### Requirements

- Java 17+
- X-PrisonAPI on your compile classpath (see [Developer API](https://github.com/Drawethree/X-Prison/wiki/Developer-API))
- Basic Spigot/Paper plugin development knowledge

### 1. Create your enchant class

```java
import dev.drawethree.xprison.api.enchants.model.XPrisonEnchantment;
import org.bukkit.entity.Player;
import org.bukkit.event.block.BlockBreakEvent;
import org.bukkit.inventory.ItemStack;

public class MyEnchant extends XPrisonEnchantment {

    // id must match the "id" field in your JSON config file
    public MyEnchant() {
        super(/* module instance */ XPrison.getInstance().getEnchants(), /* id */ 500);
    }

    @Override
    public void onEquip(Player player, ItemStack pickaxe, int level) {
        // Called when the player equips the pickaxe
    }

    @Override
    public void onUnequip(Player player, ItemStack pickaxe, int level) {
        // Called when the player removes the pickaxe
    }

    @Override
    public void onBlockBreak(BlockBreakEvent event, int level) {
        // Called when the player breaks a block in a mine
        // Add your enchant logic here
    }

    @Override
    public void reload() {
        // Re-read any values from your config here
    }

    @Override
    public String getAuthor() {
        return "YourName";
    }
}
```

### 2. Create the JSON config file

Place a JSON file in `plugins/X-Prison/enchants/myenchant.json` with at minimum:

```json
{
  "class": "com.yourplugin.MyEnchant",
  "id": 500,
  "rawName": "myenchant",
  "name": "<aqua>My Enchant</aqua>",
  "enabled": true,
  "increaseCostBy": "baseCost * pow(1.05, level)",
  "maxLevel": 100,
  "initialCost": 1000,
  "currency": "TOKENS",
  "prestige": {
    "enabled": false,
    "maxPrestige": 5,
    "requiredActivationsFormula": "1000",
    "multiplierPerPrestige": 0.1
  },
  "refund": {
    "enabled": true,
    "guiSlot": 35,
    "percentage": 40.0
  },
  "gui": {
    "name": "<aqua>My Enchant</aqua>",
    "material": "BOOK",
    "customModelData": 0,
    "slot": 35,
    "description": [
      "<gray>This is my custom enchant.</gray>"
    ]
  }
}
```

The `id` in the JSON must match the id passed to the `super()` constructor in your Java class.

### 3. Register and unregister

In your plugin's `onEnable` and `onDisable`:

```java
private MyEnchant enchant;

@Override
public void onEnable() {
    enchant = new MyEnchant();
    XPrison.getInstance().getAPI().getEnchantsAPI().registerEnchant(enchant);
}

@Override
public void onDisable() {
    XPrison.getInstance().getAPI().getEnchantsAPI().unregisterEnchant(enchant);
}
```

### 4. Declare the dependency

In your `plugin.yml`:

```yaml
depend: [X-Prison]
```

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
| `gui.material` | string | Bukkit material name for the GUI item |
| `gui.slot` | int | Inventory slot in the enchant GUI |
| `gui.description` | string[] | Lore lines (supports MiniMessage) |
