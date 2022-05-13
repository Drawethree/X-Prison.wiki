***
## Q: What server versions are supported ?
Ultra Prison Core is supported on Minecraft server versions **1.8.8**, **1.8.9**, **1.9.x**, **1.10.x**, **1.11.x**, **1.12.x**, **1.13.x**, **1.14.x**, **1.15.x**, **1.16.x**, **1.17.x** and **1.18.X** . On other version plugin was not tested so its not supported.

***
## Q: I have issue! Where can I report it ?
I do apologize for any issue you encounter. Fortunately, I am here to help you as quickly as I can. Please report the issues [**here**](https://github.com/Drawethree/UltraPrisonCore/issues), or contact me on [**My Discord**](https://discord.gg/N5jyxg35PD) server.

***
## Q: Does this plugin also have its own scoreboard system ?
No it does not. There are tons of MVdW/PAPI placeholders that should be helpful for your players to be displayed via your own scoreboard system (FeatherBoard for example)

***
## Q: Does this plugin support Hex Colored messages / item lores / other things ?
Yes of course! Format is "&#XXXXXX"

***
## Q: Does this require any dependencies ?
Yes it does. Its required to have WorldEdit, WorldGuard, Vault and helper installed on your server.

***
## Q: Plugin was not loaded and some SQL error appeared on console.
Please check if you have set the right SQL credentials in config.yml. Then reload/restart the server.

***
## Q: Does this plugin also have its own prison mines system ?
Yes it does. Our mine system has very easy GUI-like setup JetsPrisonMines and its optimised. 

***
## Q: Blocks are not breaking when trying to mine with pickaxe, what should I do ?
If you have any custom enchants applied to your tool, please double check if you have correctly set-up your WorldGuard region.
Block breaking with custom enchants is allowed only in WorldGuard regions starting with "mine" prefix.

***
## Q: Can you add a new custom enchant ?
Yes sure! I am waiting for that kind of question. Just create a ticket on Discord and describe me your idea :)
Actually, You can create your own custom enchants! See [this](https://github.com/Drawethree/UltraPrisonCore/wiki/Creating-Custom-Enchants) thread.

***
## Q: How can I hook into Essentials Kits to give my players your custom enchants ?
Please download our [Essentials Kits Addon](https://www.spigotmc.org/resources/87804/) and follow the setup guide on plugin's page.


***
## Q: I am unable to start the plugin. Its showing red in plugins list.
Please make sure that you have all required dependencies such as WorldEdit, WorldGuard, Vault and helper installed on your server. If the plugin does not still load, please make sure you have all dependencies up-to-date for your server version and also economy provider installed such as EssentialsEconomy for Vault. 

