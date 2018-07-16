# Overview
Combat is one of the core gameplay aspects of Veloren. The combat in Veloren is designed to be simple enough to pick up and understand, but deep enough to provide more avid players the ability to experiment and optimize their build and style.
## Movement
The player will be able to jump, roll, walk, glide, and ride mounts while in combat. Gliding and mounting will not be changed for combat until it becomes a balance problem.
## Power
Power (pwr) is what determines the impact of the player's skills. The player's power is determined through the following formula:
```
(([stat level] + [stat bonuses]) / 2) + [weapon damage]
```
Where the `stat level` is the player's level in the stat that the weapon uses.

**Example**  
A Melee character who has trained twice would have the following stats:
```
9 str
3 dex
3 int
```
They wield the following sword:
```
5 damage
Requires 3 str to wield
```
And the following armor:
```
Head: Nothing
Gloves: Nothing
Torso:
  - 3 def
  - +2 str
Boots: Nothing
```
Their resulting power would be calculated as follows:
```
[(9 + 2) / 2] + 5 = 10.5 pwr
```
## Awareness
Enemy awareness is determined by whether they can see or hear the player. Enemies can see in front of them, and hear players within a certain radius around them. The heaviness of the player's armor, their vicinity to the enemy, and whether the player is in the enemy's cone of vision determine how aware the enemy is of the player.
Different enemies may have different hearing capabilities, lines of sight, or vision ranges. Darkness may affect visibility of some enemies.

Every player will be able to walk by holding the walk key (LShift by default). Walking will prevent the player from making any sound.

The Assassin's Stealth skill completely nullifies enemy awareness.
## Defense
Defense is a flat reduction to incoming damage.
## Stun
When stunned, an entity will fall to the ground and be unable to do anything.
## Mana
*This system is tentative and highly subject to change*  
Every player will start with 0 mana and gain 5 mana every time they train. All classes have a mana pool, and use it to "cast" their skills.
## Training
In every town, there will be a trainer. The player can pay the trainer to "train" them, which will boost their core stats (`str`, `int`, and `dex`) and their mana.
## XP, Levels, and Skill Points
There will not be levels, XP, or skill points in this game. Instead, you pay a trainer to level your stats and learn new skills.