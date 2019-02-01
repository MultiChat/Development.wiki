**MultiChat works straight out of the box.**

Simply drop the multichat.jar file in the plugins folder of your proxy and local servers.

## Detailed installation guide

1. Download the latest version of MultiChat from [spigotmc.org](https://www.spigotmc.org/resources/multichat.26204/)
2. Place the downloaded jar file in your _**Proxy**_ plugins folder. This is the folder called `plugins` that is in the same directory as `bungeecord.jar` or `waterfall.jar`.
3. Place the downloaded jar file in your _**Spigot**_, _**Bukkit**_, _**Paper**_ or _**Sponge**_ plugins folders. This is the folder called `plugins` in the same directory as `spigot.jar`, `craftbukkit.jar`, `spongeforge.jar`, `spongevanilla.jar` or `paperclip.jar` depending on what software you use.

_Installing MultiChat on your individual local servers allows the plugin to fetch information such as prefixes, nicknames etc. It also allows MultiChat to execute commands triggered by chat rules or anti-spam activating._

4. If you wish for MultiChat to get the prefixes and suffixes from your local servers*, then you need to make sure you have [Vault](https://www.spigotmc.org/resources/vault.34315/) installed. (_*If you use Sponge, this step is not required_) Using Vault allows MultiChat to fetch prefixes/suffixes from LuckPerms, GroupManager, PEX and many more Spigot plugins.

5. Start up (or re-start) your Bungeecord/Waterfall server and any Spigot/Bukkit/Paper/Sponge servers that you placed the JAR into. (DO NOT USE /RELOAD OR /GRELOAD)

6. You should see a message in the start-up log indicating MultiChat has been loaded on Bungeecord/Waterfall, and that MultiChatBridge has been loaded on Spigot/Bukkit/Paper/Sponge.

7. You're done! MultiChat is now installed on your servers and it is time to start [configuring](https://github.com/MultiChat/Development/wiki/Configuration) it...