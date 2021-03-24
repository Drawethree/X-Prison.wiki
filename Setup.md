# Installing plugin to your server:
1. Download **latest version** of UltraPrisonCore
1. Download **[helper](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar)**, **WorldEdit**, **WorldGuard** and **Vault** plugins, as they are **required** as dependencies. You can optionally download **JetsPrisonMines** for mines setupping as this is not included as feature. Don't worry about **helper **plugin, its just a library :)
1. Extract **UltraPrisonCore-X.X.X.jar** to _/plugins_ folder of your Minecraft Server
1. **Restart/Reload** the server
1. After restart, please select your database system _/plugins/UltraPrisonCore/config.yml_. You can either use **SQLite** as local database, or **MySQL** as remote database. If you wish to select **MySQL**, please set also your connection credentials in config section.

* _Note: Java 8 and above is required_
* _Note: If you would like to use Essentials Kits along with custom enchants from this plugin, please see [Essentials Kits Addon](https://www.spigotmc.org/resources/87804/)_

# Setting up the plugin:
* _Note: There are lot of useful commands to gain the best from the plugin. Definitely check out Command wiki page!_
* _Note: Most of the setup is done via configuration files._

1. **For each** of your **prison mines**, create a **WorldGuard** region by _/rg define <name>_ that starts with "**mine**", for example "**mine-a**". Otherwise token rewards and custom enchants will not work for certain mines. **Plugin does not contain prison mines feature!** You need to use your own prison mines system, for example _JetsPrisonMines_ that is fully supported. 
1. **For each** of your **prison mines**, do **/sellprice <price>** with a **block in your hand** that is mined from that mine to configure **selling prices of items**. **You must be standing in mine region to do this!**
1. If you would like to use **autominer region**, please create **WorldGuard** region called how would you like. Then visit **autominer.yml** configuration and **update** values.
1. Do not forget to **check all configuration files** and change messages to your liking! There is also lot of predefined stuff that you can change, add, or delete.
