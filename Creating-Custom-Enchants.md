# Create your own Custom Enchant
From version **1.1.12** of **UltraPrisonCore** you are able to create custom enchants. 
With little of **Java Development knowledge** along with **Spigot API**, you should be able to easily create your own enchants. 
Please see example how to create your custom enchants [here](https://github.com/Drawethree/UltraPrisonCore-TestEnchant)

## Main class example
```java
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

/**
 * Main class of our plugin. Before creating a plugin, please make sure you have UltraPrisonCore and spigot in your classpath!
 */
public final class UltraPrisonTestEnchant extends JavaPlugin {

    private TestEnchant enchant;

    @Override
    public void onEnable() {

        //Firstly check if we have UltraPrisonCore loaded. Make sure to add depend: [UltraPrisonCore] into plugin.yml!

        if (Bukkit.getPluginManager().getPlugin("UltraPrisonCore") == null) {
            this.getLogger().warning("Unable to hook into UltraPrisonCore! Disabling...");
            this.getServer().getPluginManager().disablePlugin(this);
            return;
        }


        //Create our custom enchant
        this.enchant = new TestEnchant();

        //Register it
        this.enchant.register();

        //You are done. Have fun with your custom enchants! :)

    }

    @Override
    public void onDisable() {
        //You do not have to unregister the enchant. UltraPrisonCore will handle that for you :)
    }
}
```

## TestEnchant class example

```java
import me.drawethree.ultraprisoncore.enchants.UltraPrisonEnchants;
import me.drawethree.ultraprisoncore.enchants.enchants.UltraPrisonEnchantment;
import org.bukkit.entity.Player;
import org.bukkit.event.block.BlockBreakEvent;
import org.bukkit.inventory.ItemStack;

import java.util.concurrent.ThreadLocalRandom;

/**
 * Class name of your custom enchant. When creating custom enchants please make sure that your class extends 'UltraPrisonEnchantment'
 */
public class TestEnchant extends UltraPrisonEnchantment {

    /**
     * Class attribute chance - Represent the chance of triggering the enchant
     */
    private final double chance;

    /**
     * Constructor of your custom enchant. You can load any parameters after calling super() constructors. Make sure to include unique id!
     * Please make sure that enchants.yml config in UltraPrisonCore (not in this plugin) has this enchant properties in config!
     */
    public TestEnchant() {
        super(UltraPrisonEnchants.getInstance(), 99);
        this.chance = this.plugin.getConfig().get().getDouble("enchants." + id + ".Chance");
    }

    /**
     * Overridden method what should be done when player equips pickaxe with this enchant
     *
     * @param p       Player who equipped
     * @param pickAxe ItemStack of pickaxe that is held in hand
     * @param level   level of enchant
     */
    @Override
    public void onEquip(Player p, ItemStack pickAxe, int level) {
        p.sendMessage("You have equipped a pickaxe with TestEnchant!");
    }

    /**
     * Overridden method what should be done when player un-equips pickaxe with this enchant
     *
     * @param p       Player who equipped
     * @param pickAxe ItemStack of pickaxe that is held in hand
     * @param level   level of enchant
     */
    @Override
    public void onUnequip(Player p, ItemStack pickAxe, int level) {
        p.sendMessage("You have unequipped a pickaxe with TestEnchant!");
    }


    /**
     * Overridden method what should be done when player breaks a block in mine with this enchant
     *
     * @param e            BlockBreakEvent
     * @param enchantLevel level of enchant
     */
    @Override
    public void onBlockBreak(BlockBreakEvent e, int enchantLevel) {
        if (this.chance * enchantLevel >= ThreadLocalRandom.current().nextDouble(100)) {
            e.getPlayer().sendMessage("You have triggered the enchant!");
        }
    }

    /**
     * Overridden method to get author who created this enchant.
     *
     * @return String - name of author
     */
    @Override
    public String getAuthor() {
        return "Drawethree";
    }
}
```

## This is what you will add into enchants.yml of UltraPrisonCore
```yaml
  '99':
    RawName: test
    Name: '&bTest Enchant'
    Material: BOOK
    Enabled: true
    InGuiSlot: 47
    Increase-Cost-by: 5000
    Max: 250
    Chance: 9.0E-5
    Cost: 5000
    Description: '&7&o(( This is our custom enchant! ))'
    Refund:
      Enabled: true
      InGuiSlot: 47
```
