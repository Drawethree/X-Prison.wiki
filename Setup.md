# Installing plugin to your server:
1. Download **latest version** of X-Prison
1. Download **[helper](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar)**, **WorldGuard** plugins, as they are **required** as dependencies. Don't worry about **helper **plugin, its just a library :) 
1. Extract **X-Prison-X.X.X.jar** to _/plugins_ folder of your Minecraft Server
1. **Restart/Reload** the server
1. After restart, please select your database system _/plugins/X-Prison/config.yml_. You can either use **H2** as local database, or **MySQL** as remote database. If you wish to select **MySQL**, please set also your connection credentials in config section.

* _Note: Java 17 and above is required_

# Setting up the plugin:
* _Note: There are lot of useful commands to gain the best from the plugin. Definitely check out Command wiki page!_
* _Note: Most of the setup is done via configuration files._

1. Create **prison mines** by **/mines create [name]**. Before doing so, you need to have a **selection** ready using **/mines tool**. After you create a mine, **add some blocks** (contents) to it by **holding a block in your hand** and running **/mines addblock [name]** command. After adding blocks, open up a **mine panel** by **/mines panel [name]** and perform detailed GUI setup.
1. **For each** of your **prison mines**, **WorldGuard** region is created automatically named same as the name of mine you specified. Please make sure to manually set flag **'upc-enchants'** to **ALLOW** by running command _/rg flag [name] upc-enchants ALLOW_, otherwise enchants will not be able to work in this region and blocks will not be mineable.
1. Setup sellprices of blocks by **/sellprice [price] [mine]** with a **block in your hand** to configure **selling prices of items** or use the mine panels GUI.
1. If you would like to use **autominer region**, please create **WorldGuard** region called how would you like. Then visit **autominer.yml** configuration and **update** values.
1. Do not forget to **check all configuration files** and change messages to your liking! There is also lot of predefined stuff that you can change, add, or delete.
1. You can enable / disable specific modules inside the config.yml (here are the main prison settings) and in separate .yml files you can define each module features and behavior. Happy setup!