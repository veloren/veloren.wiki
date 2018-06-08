# Overview
_Disclaimer: Everything on this page is subject to change. The information on this page will likely change several times throughout the course of development. All discussion and suggestions can be found on the [Discord](https://discord.gg/kjwJwjK), in #classesandcombat._

The class tree and combat system are designed to be simple to learn, but have enough depth to encourage players to experiment.  
The class system is comprised of three main classes: Melee, Ranged, and Magic. Each of these classes has several subclasses, each with its own unique playstyle and skills. The classes are centered around the three core stats: Intelligence, Strength, and Dexterity. These stats are also used in determining whether equipment is usable for a player.

<details open>
<summary><h1>Stats</h1></summary>

## Overview
Stats are the core concept behind the design of the classes and combat systems. The player has three stats for this system: Intelligence (int), Strength (str), and Dexterity (dex). Each class has a distinct focus on one of the stats from the beginning. The player will be able to choose one of six subclasses, each of which has a second stat focus. The specifics of which subclasses focus on which stats are defined in the sections in Classes. All equipment also has stat requirements: If the player's stats reach the minimum requirement(s), then the equipment is equippable. This is to avoid class locking, which can make a lot of loot completely useless to a player.
</details>

<details open>
<summary><h1>Classes</h1></summary>
_Many of the classes on a stat specialty branch can be easily combined. A lot of classes seem to serve similar purposes, while being aesthetically different. The Melee and Ranged classes could easily benefit from being compressed, but the Magic class would suffer from lack of variety._

### Branches
Adjacent classes have overlapping skills that allow the player to branch off of their subclass, allowing for mixed builds. Adjacent subclasses are designed to synergize, which allows fluid, flexible, and balanced builds. As an example, an Elementalist (magic+str) and a Summoner (magic+int) may have an overlap on the "Summon Elemental" skill, which would allow the Elementalist to learn Elementalist skills that branch off of "Summon Elemental", and allow the Summoner to learn Elementalist skills that branch off on the other side of the same skill.

<details open>
<summary><h2>Melee</h2></summary>
<p align="center">
	<img alt="Melee Skill Tree" src="https://raw.github.com/veloren/game/master/misc/meleeskilltree.png">
</p>
The Melee class has a focus on the Strength stat. _This class encompasses both rogue-like and warrior-like classes, for simplicity's sake._

### Dexterity  
#### Assassin
The Assassin is the first of the two Melee Dexterity subclasses. They are a stealth and critical hit focused class, with the ability to turn invisible for a limited amount of time and bonuses to critical hit ratio.
#### Duelist
The Duelist is the second of the two Melee Dexterity subclasses. They are a dual-wielding focused class, with skills that benefit wielding two melee weapons.
### Strength  
#### Beserker
The Beserker is the first of the two Melee Strength subclasses. They are a two-handed focused class, with skills that benefit wielding a two-handed weapon.
#### Knight
The Knight is the second of the two Melee Strength subclasses. They are a sword-and-shield focused class, with skills that benefit wielding a sword and shield.
### Intelligence  
#### Paladin
The Paladin is the first of the two Melee Intelligence subclasses. They are a support focused class, with skills that buff and heal allied players.
#### Battlemage
The Battlemage is the second of the two Melee Intelligence subclasses. They are a magic focused class, with skills that enhance their weapon's power and attributes.
</details>


<details open>
<summary><h2>Ranged</h2></summary>
<p align="center">
	<img alt="Ranged Skill Tree" src="https://raw.github.com/veloren/game/master/misc/rangerskilltree.png">
</p>
The Ranged class has a focus on the Dexterity stat.

### Intelligence  
#### Bard
The Bard is the first of the two Ranged Intelligence subclasses. They are a support focused class, with musical skills that buff and heal other players.
#### Druid
The Druid is the second of the two Ranged Intelligence subclasses. They are a magic focused class, with nature skills that enhance their weapon's power and attributes.
### Dexterity  
#### Marksman
The Marksman is the first of the two Ranged Dexterity subclasses. They are a stealth and critical hit focused class, with abilities that enhance their aim and guarantee critical hits.
#### Scout
The Scout is the second of the two Ranged Dexterity subclasses. They are a mobility focused class, with abilities that enhance their attack speed and mobility.
### Strength  
#### Trapper
The Trapper is the first of the two Ranged Strength subclasses. They are a strategy focused class, with skills that set the battlefield and control a battle.
#### Hunter
The Hunter is the second of the two Ranged Strength subclasses. They are a damage focused class, with skills that deal high damage and benefit closer ranged play.
</details>

<details open>
<summary><h2>Magic</h2></summary>
<p align="center">
	<img alt="Magic Skill Tree" src="https://raw.github.com/veloren/game/master/misc/magicskilltree.png">
</p>
The Magic class has a focus on the Intelligence stat. _This class is in the most flux at the moment, with a couple alternatives for subclasses. The original magic tree written for this idea had six highly individual classes with a more individualistic focus. The newer alternative idea is six elemental classes with a more cohesive theme. The elements would fit most of the classes that were already listed._

### Strength  
#### Warlock
The Warlock is the first of the two Magic Strength subclasses. They are a single-target damage focused class, with skills that deal high damage to single targets. _Elemental alternative: Metal or Lightning. The player can summon and throw melee weapons with their skills, or chain Lightning through crowds of enemies_
#### Elementalist
The Elementalist is the second of the two Magic Strength subclasses. They are a blast damage focused class, with skills that deal high AoE damage, often hitting multiple enemies at once. _Elemental alternative: Fire_
### Intelligence  
#### Summoner
The Summoner is the first of the two Magic Intelligence subclasses. They are a summoning focused class, with skills that summon minions that aid them in fighting. _Elemental alternative: Earth. The player can summon Golems made from rock and earth_
#### Cleric
The Cleric is the second of the two Magic Intelligence subclasses. They are a support focused class, with skills that buff and heal allied players. _Elemental alternative: Water_
### Dexterity  
#### Alchemist
The Alchemist is the first of the two Magic Dexterity subclasses. They are a crafting hit focused class, with skills that make and throw magical potions and bombs to damage and debuff the enemy, and potentially heal and buff allied players. _Elemental alternative: Ice. The player can use ice to freeze and debuff enemies in a similar manner to alchemist's potions_
#### Hexer
The Hexer is the second of the two Magic Dexterity subclasses. They are a buff/debuff focused class, with skills that heavily buff/debuff enemies and players.
_Elemental alternative: Air or Wood. Neither of these two elements really fit this niche, but some of the other classes cover the buff/debuff type so this may not be a problem. Wood would end up being similar to a more conventional Druid than the one in the Ranged class, which may pose an issue. How do you make a moveset for Air?_
</details>
</details>

<details open>
<summary><h1>Equipment</h1></summary>

## Overview
Weapons and armor will have minimum stat requirements, as explained under Stats. All equipment can have modifiers, which can provide the player with buffs, add effects to the equipment, etc.. All equipment will also have a certain rarity: Poor (grey), Common (white), Uncommon (green), Rare (blue), Epic (purple), Legendary (orange), and Boss (yellow). Boss rarity items will only be dropped by boss level enemies.
## Weapons
Weapons will have a number of different types. Currently, the types are undefined. They will likely fall along the lines of one handed, two handed, bow, staff, etc.
## Armor
Armor will be available for the head, torso, arms and legs. The player can mix and match armor pieces. The player will have the option to hide head armor. Armor can be "cursed", which would provide a heavy buff mod alongside a debuff mod that may make the armor extra useful or completely useless to different players. Certain armor sets will provide set bonuses, which allow the player extra utility for wearing the full set.
## Utility Scrolls
Utility Scrolls are an item that allow any class to use the spell it contains. These spells will _not_ be any of the abilities from the Magic classes, but will rather be utility-focused. _Perhaps we can make these expendable?_
## Enchantment Books
Enchantment Books are an item that allow the player to add the mod it contains to their armor at Enchantment Tables.
</details>

<details open>
<summary><h1>Combat Mechanics</h1></summary>

## Movement
The player will be able to jump, roll, walk, glide, and ride mounts while in combat. Gliding and mounting will not be changed for combat until it becomes a balance problem.
## Power
Power (pwr) is what determines the impact of the player's skills. The player's stats alongside the equipment used determine their overall power. As such, a Hexer (Magic+dex, or int+dex) with armor that provides Int bonuses and a dagger that provides Dex bonuses will do more damage than a Beserker (Melee+str, or str+str) that wields the same armor and weapons, due to the fact that the Hexer's focused stats align with the equiment he possesses.
## Stealth
Every player will be able to walk by holding the walk key (LShift by default). Walking will prevent the player from making any sound, which would cause any creature not to notice if the player walks behind them. The enemies will have cones of vision. If the player crosses the enemy's vision, the enemy will see the player and the player will no longer be in stealth.
</details>