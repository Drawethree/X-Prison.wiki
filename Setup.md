# Installing plugin to your server:
1. Download **latest version** of UltraPrisonCore
1. Download **[helper](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar)**, **WorldEdit**, **WorldGuard** and **Vault** plugins, as they are **required** as dependencies. Don't worry about **helper **plugin, its just a library :)
1. Extract **UltraPrisonCore-X.X.X.jar** to _/plugins_ folder of your Minecraft Server
1. **Restart/Reload** the server
1. After restart, please select your database system _/plugins/UltraPrisonCore/config.yml_. You can either use **SQLite** as local database, or **MySQL** as remote database. If you wish to select **MySQL**, please set also your connection credentials in config section.

* _Note: Java 8 and above is required_
* _Note: If you would like to use Essentials Kits along with custom enchants from this plugin, please see [Essentials Kits Addon](https://www.spigotmc.org/resources/87804/)_

# Setting up the plugin:
* _Note: There are lot of useful commands to gain the best from the plugin. Definitely check out Command wiki page!_
* _Note: Most of the setup is done via configuration files._

1. Create **prison mines** by **/mines create [name]**. Before doing so, you need to have a **selection** ready using **/mines tool**. After you create a mine, **add some blocks** (contents) to it by **holding a block in your hand** and running **/mines addblock [name]** command. After adding blocks, open up a **mine panel** by **/mines panel [name]** and perform detailed GUI setup.
1. **For each** of your **prison mines**, create also **WorldGuard** region by _/rg define [name]_. After region is created, please make sure to set flag **'upc-enchants'** to **ALLOW** by running command _/rg flag [name] upc-enchants ALLOW_, otherwise enchants will not be able to work in this region.
1. **For each** of your **prison mines**, do **/sellprice [price]** with a **block in your hand** that is mined from that mine to configure **selling prices of items**. **You must be standing in mine region to do this!**
1. If you would like to use **autominer region**, please create **WorldGuard** region called how would you like. Then visit **autominer.yml** configuration and **update** values.
1. Do not forget to **check all configuration files** and change messages to your liking! There is also lot of predefined stuff that you can change, add, or delete.
