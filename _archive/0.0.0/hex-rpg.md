---
lang: en
title: Hex RPG
subtitle: Simplified and Extended D&D 5e
author: [Matthew T. C. Boyea]
date: October, 2026
subject: Hex RPG
keywords: [hex rpg, rpg, ttrpg, dungeons and dragons, d&d, dnd, 5th edition, 5e, expansion]
_default: hex-divinity
---
## Disclaimer

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd.
The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

The creator of this work does not claim ownership of any third-party material used in it; ownership of that material remains with its respective rights holders.

## Introduction

This specification provides simple rules to simulate a fantasy world, as a fun game.
This game is to:

1. Codify important information about the game world.
2. Guide the Game Master to generate a fun role-playing experience for all Players.
3. Provide a fast and engaging combat system that rewards tactics and creativity.

The game is meant to be approachable, while providing a strong foundation for expansion.
If part of the system doesn't work for you, change it or ignore it.
The most important thing is to have fun.

### Play

To begin, one person is chosen to be the Game Master (GM), and everyone else will be Players.

- The GM prepares Adventures which include any number of Maps, Scenarios, and Creatures.
- The Players prepare their Player Creature (PC).

The gameplay loop is as follows:

1. The GM describes a Scene.
2. The Players describe what they want their PC to do.
3. The GM determines what game rules apply and narrates the results.

Some physical stationary will be needed to play this RPG.

Qty|Item                |Purpose
---|---                 |---
2  |Erasable Hexes Map  |
2  |Erasable Squares Map|
500|0.6in Binder Clips  |Secure papers together
12 |d20 d12 d10 d8 d6 d4|Dice

## Core Mechanics

### Creatures

### Level

Each Creature will have a Level (LV).
A Creature's LV should reflect their danger on a setting-wide scale.
Player Creatures cannot rise above LV 20.

LV   |Threat Group    |Description
---  |---             |---
0    |Minor Threat    |Creature endangers an unskilled adversary
1-4  |Personal Threat |Creature endangers a skilled adversary
5-8  |Local Threat    |Creature endangers a city
9-12 |Regional Threat |Creature endangers a region
13-16|National Threat |Creature endangers a nation
17-20|Planetary Threat|Creature endangers a planet
21-24|Universal Threat|Creature endangers a spacial reality

: Creature Danger by Level

### Abilities

Each Creature will have different strengths and weaknesses.
These are referred to as Abilities.

Ability  |Short|Description
---      |---  |---
Vigor    |VIG  |Power, health, and endurance
Dexterity|DEX  |Agility, reflexes, and finesse
Wisdom   |WIS  |Reasoning, memory, and perception
Charisma |CHA  |Will, autonomy, and social influence

: Ability Descriptions

### Ability Score Modifiers

A Creature's aptitude in each Ability is represented by an Ability Score Modifier (ASM).
A creature has one ASM per Ability.
The ASM should range from +6 to -6 where +0 represents an Average capability.

ASM|Description
---|---
-6 |Incapable
-5 |Feeble
-4 |Inadequate
-3 |Deficient
-2 |Weak
-1 |Impaired
+0 |Average
+1 |Capable
+2 |Competent
+3 |Advanced
+4 |Exceptional
+5 |Elite
+6 |Legendary

: Ability Score Modifiers

### Proficiencies

Each Creature might have aptitude for specific skills.
These are referred to as Proficiencies.
A Creature either has or doesn't have each Basic Proficiency.
Basic Proficiencies:

Proficiency   |Ability|Example Use
---           |---    |---
Vigor Save    |VIG    |Resist bodily threats such as poison, disease, exhaustion, or extreme physical strain
Dexterity Save|DEX    |React to avoid sudden physical dangers such as traps, falling debris, or explosions
Wisdom Save   |WIS    |Resist threats to your understanding, judgement, or perception
Charisma Save |CHA    |Resist threats to your will, identity, or autonomy
Might         |VIG    |Exert significant physical force to lift, break, shove, or grapple
Agility       |DEX    |Act with coordination, speed, and control
Finesse       |DEX    |Perform a delicate task requiring intricate movements
Stealth       |DEX    |Hide, move quietly, or otherwise avoid being detected
History       |WIS    |Recall facts about past events, people, cultures, or institutions
Nature        |WIS    |Recall or interpret information about biology, weather, or terrain
Perception    |WIS    |Notice details using your senses such as sounds, smells, or form
Deception     |CHA    |Mislead others through words, actions, disguises, or other false impressions
Intimidation  |CHA    |Influence others through threats, forceful behavior, or other displays of power
Persuasion    |CHA    |Influence others through reason, tact, sincerity, or negotiation

: Basic Proficiencies

A creature may also have proficiencies for using specific weapons, armor, tools, and languages.

### Proficiency Modifier

A Creatures's Proficiencies are represented by a Proficiency Modifier (PM).
A creature has one PM, determined by their Level (LV).

LV |PM
---|---
1  |+2
2  |+2
3  |+2
4  |+2
5  |+3
6  |+3
7  |+3
8  |+3
9  |+4
10 |+4
11 |+4
12 |+4
13 |+5
14 |+5
15 |+5
16 |+5
17 |+6
18 |+6
19 |+6
20 |+6
21 |+7
22 |+8
23 |+9
24 |+10

: PM by LV

### Ability Checks

When a Creature attempts to take an Action where the outcome is uncertain, the GM will have the controller of that Creature roll an Ability Check to determine success or failure.
An outcome is uncertain when any of the following is true:

- The Action requires skill.
- There is a negative consequence for failure.
- Time to complete the Action is limited.

For an Ability Check, roll 1d20 and add the relevant Modifiers as determined by the GM.
The Ability Check was successful if its result meets or exceeds a Difficulty Class (DC).

The modifiers for adding to an Ability Check are as follows:

Modifier              |Short|Description
---                   |---  |---
Ability Score Modifier|ASM  |General aptitude
Proficiency Modifier  |PM   |Specific training
Conditional Modifiers |CM   |Additional bonuses or penalties

: Ability Check Modifiers

#### Difficulty Class

A Difficulty Class (DC) is a number determined by the GM to represent the difficulty to accomplish an uncertain action.

DC |Difficulty
---|---
5  |Very Easy
10 |Easy
15 |Hard
20 |Very Hard
25 |Extremely Hard
30 |Nearly Impossible

: Examples of Difficulty Class (DC)

#### Advantage and Disadvantage

A Creature may have an Advantage or Disadvantage for their Ability Check (as determined by the GM).
When with Advantage, instead roll 2d20 and utilize the higher of the two rolled numbers.
When with Disadvantage, roll 2d20 and utilize the lower roll.
Either way, Modifiers are unaffected.

A source of Advantage cancels a source of Disadvantage and vice versa.
The maximum effect is to roll 2d20; multiple sources of Advantage do not stack.

#### Conditional Modifiers

Conditional Modifiers (CM) are bonuses or penalties granted by a specific rule.
A Conditional Modifier applies only when its stated requirements are met.
The GM has final say about whether its requirements are met in the current situation.

Examples include:

- Equipment Attributes; +1 Magic Weapon grants a +1 bonus to Attack Rolls and Damage made using that item
- Creature Attributes; Forestwise grants a bonus to Perception checks while in a forest
- Actions; Sharpshooter applies a -5 penalty to an Attack Roll to grant a +10 bonus to Damage for any Ranged Attack Action
- Conditions; Exhausted gives a penalty to Ability Checks equal to your Exhaustion LV
- Combat Rules; Flanking grants a +2 bonus to Attack Rolls when the target is positioned between the attacker and their ally

### Attribute

Attributes represent the permanent abilities of a Creature that alter standard rules or introduce Conditional Modifiers.
Examples include:

- Pack Tactics; The Creature has Advantage on an Attack Roll against a Creature if at least one ally that isn't Incapacitated is within 5ft of the target
- Sunlight Sensitivity; The Creature has Disadvantage on Ability Checks while in sunlight

### Creature Condition

Conditions are a temporary effect applied to a Creature which alters standard rules.
Basic Conditions are as follows:

Condition    |Effect
---          |---
Blinded      |When Blinded, you can't see; you automatically fail any Ability Check that requires sight; Attack Rolls against you have Advantage, and your Attack Rolls have Disadvantage
Charmed      |When Charmed, you can't intentionally harm the charmer; the charmer has Advantage against you on any CHA Ability Check
Deafened     |When Deafened, you can't hear; you automatically fail any Ability Check that requires hearing
Exhausted    |When Exhausted, you gain 1 Exhaustion LV; you die if your Exhaustion LV is 11; apply a penalty to Ability Checks equal to your Exhaustion LV; apply a penalty to Speed equal to half your Exhaustion LV
Frightened   |When Frightened, you have Disadvantage on Ability Checks while the source of your fear is within line of sight; to move towards the source of your fear, you must expend 2 times your Movement
Incapacitated|When Incapacitated, you can't speak; you can't take any Action or Reaction; your Concentration is broken
Invisible    |When Invisible, you can't be seen; Ability Rolls against you requiring sight automatically fail; Attack Rolls against you have Disadvantage, and your Attack Rolls have Advantage
Paralyzed    |When Paralyzed, you are Stunned; your Speed is 0 and can't increase; any Attack Roll that hits you is a Critical Hit if the attacker is within 5 feet of you
Petrified    |When Petrified, you and any non-magical objects you are wearing and carrying are transformed into a solid inanimate substance (usually stone); you become 10 times heavier and you cease aging; your Speed is 0 and can't increase; you automatically fail VIG (Vigor Save) and DEX (Dexterity Save) Ability Checks; Attack Rolls against you have Advantage; you have Resistance to all damage; you have Immunity to the Poisoned condition; if you would fall Unconscious, you do not fall Prone or drop whatever you're holding
Poisoned     |When Poisoned, you have Disadvantage on Ability Checks
Prone        |When Prone, your only Movement options become either to end the condition by expending Movement equal to half your Speed or to crawl by expending 2 times Movement
Restrained   |When Restrained, your speed is 0; you have Disadvantage on Attack Rolls and DEX (Dexterity Save) Ability Checks; as an Action you may re-test the saving throw against your restraints; another Creature can drag you by your restraints by expending 2 times Movement
Stunned      |When Stunned, you are Incapacitated; you automatically fail VIG (Vigor Save) and DEX (Dexterity Save) Ability Checks; Attack Rolls against you have Advantage
Unconscious  |When Unconscious, you are Paralyzed; you fall Prone and drop whatever you're holding; you are unaware of your surroundings

: Basic Conditions

### Creature Action

Each Creature may perform one Action and one Reaction at a time.
Most Creatures have access to this set of Basic Actions.

Action            |Type                |Description
---               |---                 |---
Dash              |Action              |Until the end of this turn, gain additional movement equal to your Speed
Dodge             |Action              |Until the start of your next turn, while you maintain Concentration, attack rolls against you have Disadvantage and you have advantage on DEX (Dexterity Save) Ability Checks
Hide              |Action              |Make a DEX (Stealth) Ability Check with DC 10 + WIS (Perception)
Ready             |Action              |Until the start of your next turn, while you maintain Concentration, you may utilize a Reaction to take any Action in response to a trigger you define
Help              |Action              |Until the start of your next turn, while you maintain Concentration, you may utilize a Reaction to help another creature, giving them Advantage on one Ability Check; the GM determines where this is possible
Other             |Action              |Attempt an improvised action; the GM determines whether its possible and whether it requires an Ability Check
Strike            |Melee Attack Action |Make a Melee Attack with your body or an improvised weapon for 1d4 Bash damage
Throw             |Ranged Attack Action|Make a Ranged Attack with an improvised weapon for 1d4 Bash damage
Grapple           |Melee Attack Action |Using two free hands, attempt to restrain a target within your Reach who is no more than one size larger than you; the target must succeed at their choice of a VIG (Vigor Save) or DEX (Dexterity Save) Ability Check with DC 10 + VIG (Might) or become Restrained as long as you maintain Concentration
Opportunity Attack|Reaction            |#TODO

: Basic Creature Actions

#### Actions

An Action may only be taken during your turn.

#### Reactions

A Reaction is an instant response to a trigger of some kind, which can occur on your turn or someone else's.

#### Free Actions

A Creature may also perform any number of Free Actions once, where the GM allows it.
Free Actions are Actions that can be reasonably considered to be done in an instant at Reaction speed without requiring attention.
For example:

- Speak out loud (a few statements at a time)
- Pick up an item (one at a time)
- Interact with a simple contraption such as a lever (one at a time)
- Swing open unfastened gates or doors
- Drop any number of items
- Utilize any amount of available Movement




### Play

## Creatures

Creatures are any entities that live in the game world, including Player Characters (PC).
Players control their PC, while the Game Master (GM) controls all other Creatures.

### Ability Checks

#### Modifiers

##### Conditional Modifiers

## Roleplaying / Free Roam / Roaming

As a default, #TODO
If any creature decides to attack another, Combat begins.

## Combat

#todo overview

### Surprise Turn

### Turns

### Initiative

### Hold Turn

### Attack Rolls

### Melee Attacks

### Ranged Attacks

### Concentration

### Movement

### Difficult Terrain

### Flanking

### Vision

### Cover

### Mounts

### Vehicles

## Player Characters

### Determine Ability Score Modifiers

First determine the Ability Score Modifiers (ASM) of your character.
You can roll for the scores (best for beginners), or you can do point buy (best for experienced players).

To generate random ASM, just Roll for each according to your desired difficulty.

Difficulty|Roll |Average|Description
---       |---  |---    |---
Trivial   |2d4-3|+2     |Character will be really strong
Easy      |2d4-4|+1     |Character should be stronger than usual
Standard  |2d4-5|+0     |Character should have a good mix of strengths and weaknesses
Hard      |2d4-6|-1     |Character should be weaker than usual
Extreme   |2d4-7|-2     |Character will be really weak

: Ability Score rolling method based on desired difficulty

To point buy for ASM, start with each score equal to the Average of your desired difficulty.
Then reduce scores by 1 to generate value you can spend to increase other scores, according to their costs for point buy.
You cannot reduce an ASM below -5 nor above +5.

ASM Range |Cost
---       |---
+1 or less|1
+2        |2
+3        |3
+4        |4
+5        |5

: ASM costs for point buy

### Choose Class

Choose the Class.

### Choose Race

Choose the Race.

### Choose Name

Write down the character's name.

### Determine Personality

Give the character any number of **Ideals** (desire/fear), **Traits** (virtue/vice), and **Bonds** (ally/enemy).

### Choose Equipment

Select the character's equipment.

### Level Up

A new Player Character Level (LV) is based on the highest LV among living Player Characters (PC).

Living PC LV|New PC LV
---         |---
0-1         |1
2-5         |LV-1
6-10        |LV-2
11-15       |LV-3
16-20       |LV-4

: New Player Character LV {#tbl:new-character-lv}

Select skills and spells as needed for the chosen player level according to their Class.

#### Limited Multiclassing

If a PC reaches LV 5 in its Class(es) they may choose to level up as a different Class; this is referred to as a Multiclass.
The character must have an in-world explanation for how they acquire their Subclass.

#### Milestone Leveling

Generally, the Game Master determines when players level up.
This must happen after important accomplishments OR during downtime, in-between adventures.

Above LV 10, downtime between adventures should be dedicated to training in the pursuit of gaining new skills.
When a character wants to acquire a new multiclass, feat, proficiency, or any level above 10th in a given class, they must train with a skilled tutor or ally in a similar discipline.
Each character must account for how they will survive during this time, often by caching in favors from allies or spending their coin on food and lodging.

## Basic Equipment List

## Basic Skills List

## Basic Attributes List

## Game Master

### Maps

### Mysteries

### Scenarios

### Creature Compendium
