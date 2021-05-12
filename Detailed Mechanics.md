# Player Statistics
Villager Defense keeps track of 5 player statistics that players can compare and compete for the top:

**Total Kills** - the sum of all Villager Defense monsters killed by a player in the time that the plugin was active.<br>
**Top Kills** - the highest number of kills a player achieved in one game.<br>
**Total Gems** - the sum of all gems a player has collected in the time the plugin was active.<br>
**Top Balance** - the greatest gem balance a player achieved in one game.<br>
**Top Wave** - the highest wave a player has ever reached.
# Kit Details
This section provides some additional details regarding how certain kits work. For a full list of kits and their general descriptions/costs, head to the [Kits](https://github.com/Theguyhere0/villager-defense-minigame/wiki/Players#kits) section of the [Players](https://github.com/Theguyhere0/villager-defense-minigame/wiki/Players) page.
## Gift Kits
### Phantom
The phantom kit has a unique ability, useable only as a spectator. To use this kit, use `/vd select` as a spectator of a qualified arena and choose the phantom kit. You will only be able to access the selection menu if you have the phantom kit available. If the number of active players in an arena has not reached the maximum player cap, this ability allows you to join the arena as an active player. Joining as a phantom will increase the active player count, and by extension will impact dynamic attributes such as mob count, prices, and difficulty.
## Ability Kits
### General Cooldown
The general cooldown characteristic equation applies to all kits except the mage and siren kits. The cooldown follows `y=46-e^((x-1)/12)` where x is the player level and y is the cooldown time in seconds.

[[/images/general_cooldown.png | Graph describing cooldown as a function of player level]]
### Mage Cooldown
The cooldown for the mage ability follows `y=13-e^((x-1)/12)` where x is the player level and y is the cooldown time in seconds.

[[/images/mage_cooldown.png | Graph describing mage cooldown as a function of player level]]
### Siren Cooldown
The cooldown for the siren ability follows `y=31-e^((x-1)/12)` where x is the player level and y is the cooldown time in seconds.

[[/images/siren_cooldown.png | Graph describing siren cooldown as a function of player level]]
### Mage Yield
The yield of a mage fireball follows `y=1+.05x` where x is the player level and y is the fireball yield. For reference, a ghast fireball has a yield of 1.

[[/images/mage_yield.png | Graph describing mage fireball yield as a function of player level]]
### Ninja Invisibility and Stun
The invisibility of the ninja kit is special as a traditional invisibility effect would be ineffective with armor on. When invisibility is active, monsters will not target you. If they were targeting you before the effect, they will still target you until they are hit. The stunning effect makes monsters briefly lose their target after you hit them while the ability is active.
### Potion Effect Levels
For all kits that grant potion effects excluding ninja and siren, potion effects are level 1 for player levels 1-10, level 2 for player levels 11-20, and level 3 for player levels 21-30. For the siren kit, slowness is level 1 for player levels 1-10 and level 2 for player levels 11-30. Weakness will only be applied starting at level 21 and will always be level 1. For ninja, invisibility will always be level 1.
### General Ability Duration
The general ability duration characteristic equations apply to all kits except the ninja and siren kits (and of course, the mage kit). The duration follows `y=4+e^((x-1)/4)` for `x<=10`, `y=12+e^((x-11)/4)` for `10<x<=20`, and `y=20.5+e^((x-21)/4)` for `x>20`, where x is the player level and y is the ability duration in seconds. The duration of the effect is reduced to 60% for nearby allies.

[[/images/general_duration.png | Graph describing ability duration as a function of player level]]
### Ninja Ability Duration
The ninja ability duration follows `y=4+e^((x-1)/8.5)` where x is the player level and y is the ability duration in seconds.

[[/images/ninja_duration.png | Graph describing ninja ability duration as a function of player level]]
### Siren Ability Duration
The siren ability's slowness duration follows `y=4+e^((x-1)/4)` for `x<=10`, `y=12+e^((x-11)/4)` for `10<x<=20`, and `y=20.5+e^((x-21)/4)` for `x>20` where x is the player level and y is the ability duration in seconds. The siren ability's weakness duration is reduced to 40% of the slowness duration.

[[/images/siren_duration.png | Graph describing siren ability duration as a function of player level]]
### General Ability Range
The general ability range characteristic equation applies to all kits except the mage, ninja, and siren kits. The range follows `y=2+.1x` where x is the player level and y is the range in blocks.

[[/images/general_range.png | Graph describing ability range as a function of player level]]
### Mage and Ninja Ability Range
The range of these two kits are unlimited.
### Siren Ability Range
The siren ability range follows `y=3+.1x` where x is the player level and y is the range in blocks.

[[/images/siren_range.png | Graph describing siren ability range as a function of player level]]
## Effect Kits
### Merchant
The 10% rebate essentially makes all items cost 10% less, but you still need enough gems to purchase the item at normal cost before purchasing. For example, an item that costs 200 gems will still require a balance of at least 200 gems before purchasing, but after purchasing, the balance will only lose 180 gems.
### Vampire
The vampire kit has a chance of healing half a heart for every hit dealt to monsters. The damage is based on the final damage, which means after all armor has been applied. For a final damage of 10, there is a 10% chance that the player will heal half a heart. The player cannot gain more hearts than normal through this kit.
# Shop Details
# Gems and Experience
# Mobs and Difficulty
## Game Difficulty Algorithm
# Crystal Reward Algorithm
Crystals are rewarded either when the game ends or when a player leaves a game. Crystals are awarded based on difficulty multiplier, wave, kills, and ending gem balance.
- +30 crystals per wave completed for a difficulty multiplier of 4
- +25 crystals per wave completed for a difficulty multiplier of 3
- +20 crystals per wave completed for a difficulty multiplier of 2
- +15 crystals per wave completed for a difficulty multiplier of 1
- +1 crystal per kill
- +1 crystal per 10 gems in the ending balance, rounded to the nearest integer
