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
## Dynamic Prices
If dynamic prices are on for an arena, the prices in the default shops will change depending on the number of active players in an arena. Dynamic prices do not affect custom shop prices. The price multiplier follows `y=((x-4)^2)/200+1` where x is the number of active players and y is the price multiplier.

[[/images/dynamic_prices.png | Graph describing price multiplier as a function of active players]]
## Shop Generation
Default shops are randomly generated every game at wave 1, then at subsequent waves that are multiples of 10. Each time the shops regenerate, the shop level increases by 1, although the level stops mattering after level 7. The shop is the same for everyone in the arena, and the purchase of an item by one person will not affect others' ability to purchase that item.
### Weapon Shop
The weapon shop will generate 4 swords, 4 axes, 5 ranged weapons/shields, and 3 ammunition types with the following price breakdowns:

**Sword**:
- Material:
  - Wood - 50 gems
  - Stone - 120 gems
  - Iron - 250 gems
  - Diamond - 500 gems
  - Netherite - 700 gems
- Unbreaking - +25 gems per level
- Knockback - +30 gems per level
- Sweeping - +50 gems per level
- Smite - +60 gems per level
- Sharpness - +75 gems per level
- Fire Aspect - +100 gems per level
- Mending - +250 gems

**Axe**:
- Material:
  - Wood - 40 gems
  - Stone - 100 gems
  - Iron - 220 gems
  - Diamond - 480 gems
  - Netherite - 700 gems
- Unbreaking - +25 gems per level
- Smite - +60 gems per level
- Sharpness - +75 gems per level
- Fire Aspect - +100 gems per level
- Mending - +250 gems

**Bow**:
- Base: 150 gems
- Unbreaking - +25 gems per level
- Punch - +30 gems per level
- Power - +75 gems per level
- Flame - +100 gems per level
- Infinity - +400 gems
- Mending - +250 gems

**Crossbow**:
- Base: 300 gems
- Unbreaking - +25 gems per level
- Quick Charge - +60 gems per level
- Piercing - +50 gems per level
- Multishot - +120 gems
- Mending - +250 gems

**Trident**:
- Base: 700 gems
- Unbreaking - +25 gems per level
- Loyalty - +100 gems per level
- Knockback - +30 gems per level
- Smite - +60 gems per level
- Sharpness - +75 gems per level
- Fire Aspect - +100 gems per level
- Mending - +250 gems

**Shield**:
- Base: 500 gems
- Unbreaking - +100 gems per level
- Mending - +400 gems

**Arrows**:
- Normal x16 - 45 gems
- Spectral x8 - 30 gems
- Slowness 1 x8 - 50 gems
- Damage 1 x8 - 70 gems
- Weakness 1 x8 - 50 gems
- Poison 1 x8 - 40 gems
- Slowness 2 x8 - 125 gems
- Damage 2 x8 - 175 gems
- Weakness 2 x8 - 125 gems
- Poison 2 x8 - 100 gems

**Rockets**:
- Normal x4 - 50 gems
- Super x4 - 100 gems
### Armor Shop
The armor shop will generate 4 helmets, 4 chestplates, 5 leggings, and 4 boots with the following price breakdowns:

**Helmet**:
- Material:
  - Leather - 55 gems
  - Chainmail - 140 gems
  - Iron - 160 gems
  - Diamond - 300 gems
  - Netherite - 375 gems
- Unbreaking - +25 gems per level
- Thorns - +45 gems per level
- Protection - +75 gems per level
- Projectile Protection - +50 gems per level
- Blast Protection - +35 gems per level
- Fire Protection - +25 gems per level
- Mending - +250 gems

**Chestplate**:
- Material:
  - Leather - 200 gems
  - Chainmail - 320 gems
  - Iron - 420 gems
  - Diamond - 550 gems
  - Netherite - 650 gems
- Unbreaking - +25 gems per level
- Thorns - +45 gems per level
- Protection - +75 gems per level
- Projectile Protection - +50 gems per level
- Blast Protection - +35 gems per level
- Fire Protection - +25 gems per level
- Mending - +250 gems

**Leggings**:
- Material:
  - Leather - 120 gems
  - Chainmail - 250 gems
  - Iron - 350 gems
  - Diamond - 400 gems
  - Netherite - 475 gems
- Unbreaking - +25 gems per level
- Thorns - +45 gems per level
- Protection - +75 gems per level
- Projectile Protection - +50 gems per level
- Blast Protection - +35 gems per level
- Fire Protection - +25 gems per level
- Mending - +250 gems

**Boots**:
- Material:
  - Leather - 45 gems
  - Chainmail - 60 gems
  - Iron - 120 gems
  - Diamond - 275 gems
  - Netherite - 325 gems
- Unbreaking - +25 gems per level
- Thorns - +45 gems per level
- Protection - +75 gems per level
- Projectile Protection - +50 gems per level
- Blast Protection - +35 gems per level
- Fire Protection - +25 gems per level
- Mending - +250 gems
### Consumables Shop
The consumables shop will generate 4 food items and 4 other consumable types with the following price breakdowns:

**Food**:
- Beetroot x5 - 25 gems
- Carrots x4 - 35 gems
- Bread x3 - 45 gems
- Mutton x2 - 40 gems
- Steak - 50 gems
- Golden Carrot - 80 gems
- Golden Apple - 120 gems
- Enchanted Golden Apple - 300 gems

**Potions**:
- Health 1 - 50 gems
- Health 2 - 120 gems
- Health 2 (Lingering) - 200 gems
- Strength 1 - 150 gems
- Strength 2 - 400 gems
- Regeneration 1 - 175 gems
- Regeneration 2 - 450 gems
- Speed 1 - 125 gems
- Speed 2 - 350 gems

**Care Packages**:
- Small - 200 gems
- Medium - 500 gems
- Large - 1200 gems
- Extra Large - 3000 gems

**Others**:
- Totem - 1000 gems
- Wolf Egg - 250 gems
- Golem Egg - 500 gems
- Experience Bottle - 75 gems

# Gems and Experience
## Gem Algorithm
## Experience
# Mobs and Difficulty
## Game Difficulty Algorithm
## Dynamic Difficulty
## Dynamic Mob Count
# Crystal Reward Algorithm
Crystals are rewarded either when the game ends or when a player leaves a game. Crystals are awarded based on difficulty multiplier, wave, kills, and ending gem balance.
- +30 crystals per wave completed for a difficulty multiplier of 4
- +25 crystals per wave completed for a difficulty multiplier of 3
- +20 crystals per wave completed for a difficulty multiplier of 2
- +15 crystals per wave completed for a difficulty multiplier of 1
- +1 crystal per kill
- +1 crystal per 10 gems in the ending balance, rounded to the nearest integer
