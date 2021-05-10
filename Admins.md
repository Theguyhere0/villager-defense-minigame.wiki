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
# Configuration
# Map Design Notes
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
