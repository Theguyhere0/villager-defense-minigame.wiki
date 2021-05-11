This page is meant to be a guide for admins implementing this plugin on their server.
# Installation
Go [**here**](https://www.spigotmc.org/resources/villager-defense.90055/) or check the repository releases to download the jar file for the plugin.
Once the server has been started at least once and the "plugins" folder has been created, simply add the jar file into the folder, restart the server, and let all the files generate. As simple as that!
## Dependencies
- [**HolographicDisplays**](https://dev.bukkit.org/projects/holographic-displays) (Strictly dependent for this plugin)
- A world management plugin (ex. [**Multiverse-Core**](https://dev.bukkit.org/projects/multiverse-core))
- A plugin to generate clean void worlds (ex. [**CleanroomGenerator**](https://dev.bukkit.org/projects/cleanroomgenerator))
- A plugin to manage region settings (ex. [**WorldGuard**](https://dev.bukkit.org/projects/worldguard))
- [**WorldEdit**](https://dev.bukkit.org/projects/worldedit) (Strict dependency of WorldGuard, recommended for map creation)
- [**GrassAttack**](https://www.spigotmc.org/resources/grassattack.73674/) (Recommended to attack through grass)
# Admin Panel
The admin panel is where all the setup happens for the plugin, accessible with the `/vd admin` command. This will bring up the main admin panel with options to edit the lobby, info boards, leaderboards, and individual arenas of the plugin. Descriptions and error messages should be pretty easy to follow along to set up some simple arenas, but for more detailed information, check out the [Server Setup](https://github.com/Theguyhere0/villager-defense-minigame/wiki/Server-Setup) page.
# Configuration
Most of the configuration in the plugin is at the arena level, done through the admin panel. There is only one configuration in the `config.yml` file, which is the locale or language file for the server. All player-side (not admin) messages can be customized or translated by copying and modifying the `en_US.yml` file in the languages folder. To change the language file used by the plugin, change the locale to the name of the desired language file (minus the .yml extension).

Other information in the config file relates to the version of all the different yml files that the server uses. If the console notifies of an outdated version, a manual transfer of data to the new format will be required. To do this, archive the old affected file somewhere and let the plugin generate a fresh file. Notice the change in the data structure, then perform the data transfer. Once the change has been made, the version number can safely be updated. DO NOT DO THIS WITH THE CONFIG VERSION, this must be updated by deleting the current config file and letting the plugin regenerate a new one. Unfortunately, I don't have the skill to make backward compatibility less painful, but this need should be very rare when the plugin reaches production builds.
# Map Design Notes
There are some subtle limitations with this plugin that need to be kept in mind to make sure everything runs as expected. Here are some things to be aware of when you create your maps for the arenas.
- Villagers will try to open doors to escape from zombies. If you use doors, make sure to block off access to the inside (ideally with barrier blocks). Zombies will not break down doors, which means those villagers will become effectively invulnerable. Players may also hide behind doors, which may make the map too easy (although that is up to the discretion of the map creator)
- During the day or when players aren't nearby, spiders will climb to the top of walls, making them potentially unreachable. Make sure to design walls so that spiders can't climb too far, build a void map, set the time to night, or build the map in the end or nether.
- The map clearing mechanism checks an area 200 blocks out in all directions from the player spawn. Make sure to build the map with the internal volume within this 400 x 400 x 400 block zone or mobs and items will not clear properly between games.
# Commands and Permissions
Commands in this plugin begin with /vd. There are 7 commands in this plugin, 2 of which require permissions.

**/vd admin**<br>
Requires `vd.use` permission. Opens up the admin panel where the lobby and arenas can be set up.

**/vd crystals [player] [change amount]**<br>
Requires `vd.crystals` permission. Changes the crystal balance of players. Changes can be positive or negative. Changes that bring the player's balance below 0 will just set it to 0. Mostly used for testing the plugin but may be helpful to admins.

**/vd help**<br>
No permissions required. Redirects the player to this wiki for help.

**/vd kits**<br>
No permissions required. Opens the kit menu for the player, showing the status of each kit and how much the kit costs. Also shows the player's crystal balance in the bottom right diamond.

**/vd leave**<br>
No permissions required. Allows the player to leave an active game.

**/vd stats [player]**<br>
No permissions required. Displays minigame related statistics of the player and their crystal balance. Leaving the player parameter blank opens the stats for the player issuing the command.

**/vd select**<br>
No permissions required. Opens the selection menu for kits of an arena. Can only be done before the game starts. Spectators with the phantom kit may use this command to choose the phantom kit.
