# Tutorial

- maybe giving a key is a bit too obtuse, enchant the user so they can leave the door? perma buff, when they aren't in tutorial the buff goes away. remove the door?

# Skill Training

- let people spend gold on skill training

# Attacks

- attacks with multiple elements pick the lowest resistance on the target (not hit multiple times)
- synergize melee attack helper. pick an item, and when trying to fumble, grab it from anywhere. also, do not let a single attack proceed if the item cannot be used.
- When doing/taking damage, track a series of middleware for calculating what to apply of each damage type. Some middleware should be pushed, some shifted (attributes pushed, for example, so they are calculated last). The middleware should transform a hash { [damageType]: number }

# Buffs, Spells

- declare all static data in an interchange file (shared folder, yml) - buffs (static data too), items, etc. maps are still dynamic. client should import everything  where possible. books will need a new format to indicate what items refer to which pages etc

- try to create data driven spells/ with building blocks:

  - "scaleINT(X)" and other stat scales
  - "revive"
  - range(x)

all "recent" effects should not have their own independent thing, each effect should also be data driven and able to be changed at runtime

# Spells

- Skills get a cast modifier (rating?) instead of using stats. When using a skill, the modifier is calculated by using skills/stats (which is then used to derive duration and damage).
- Trait bonuses are added AFTER the rating.
- spell accuracy, similar to normal accuracy, but scales based on int/wis (class-based). should not affect buffs or heal spells
- rip channeled spells out of buffs and make them into cast bars
- add transform spells ("become an avatar of X, +Y stats")
- AoE attacks should check x/y for monsters instead of looping over all

# Spell Targetting

better determine casting/cast targets so using an item and casting a spell don't cause weird situations

maybe "canTargetSelf" needs to be a flag for some spells? maybe attackEffect and useEffect need to be separate? if that's the case, gems need to say whether something is an attackEffect or useEffect and old items will need to be updated)

there may also need to be a wearEffect for effects that cast on equip. this would be different from a normal useEffect in that useEffect when worn would be able to be cast, whereas wearEffect would be cast on the user when equipped.

situations:

- cast spell from equipping (auto-equip->cast)
- cast spell from equipment (equip->cast)
- cast spell from macro (click->click target)
- cast spell from macro w/ directions (click, type dir)
- cast spell on self (click->right click)
- cast spell from item (right click->target self)
- cast spell from item (attack->target enemy)

# Buffs

- track endsAt for effects so client doesnt need updates every tick for effect duration
- Buffs should be unique per caster (instead of fighting each other) if they are debuffs. buffs should overwrite.
- spells should not automatically overwrite anything! they should be forced to specify what they overwrite, if anything, and if they're unique (ie, don't stack) or not (allowed per caster). 
- this would allow for effects that consume other effects to do additional damage or some such
- store buffs by type (damage reduction, damage boosting, stat boosting, type changing) so they can be more easily iterated over. also, spells with multiple types should be more easily supported by this. spells that have no reason to exist in multiplies (buffs) should be stored as an individual node. 

{
  Truesight
  _damage: {
    Burning-Target1,
    Burning-Target2
  }
  _outgoing: [Slayer]
  _incoming: [Barrier, OtherBarrier]
}

only some need to be iterated over per tick, those should be isolated (damage abilities, for example). all of them will need to be checked each tick for expiration though.

# Stats

- Cap base stats by max level - store all level-related code in a similar place so it can all be updated when level cap is increased. base stats should not be able to exceed 25 by level 50.
- offense/defense should only add bonuses based on opponents offense/defense to make stacking it to infinity less valuable. it should add only bonuses, and only if you're better than the target. it should cap at +25% offense/defense values (probably)
- Make all luck rolls have a modifier starting with 10, multiply top and bottom by 10 so it cans be made slightly negative. Also, make sure it's a min of 1 always. 
- luck should boost crit chance
- new threat stat that multiplies threat gained
- Nerf item find by a divisor - every X luck should increase item find by 1. this way +1 luck isnt a linearly good +1 item find
- cap xp gain on a map by either the max level in the game, or something for the map - probably the former

# Items

- weapons/armor should have a limited number of upgrade slots (vendor items = 0, lair items = 2? idk)
- rune scrolls: will now go in a codex. bound to player, they get a new slot every 5 levels. can hold one scroll per skill in the codex
- gems: gems will need to be nerfed. limits will be removed.
- gems: some gems should be limited by the SLOT they go into instead of a quantity
- all: pad/gem enhancements should only work if the target item is <= pad item level (a level 65 gem can't go into a level 30 item)
- corpses: corpses need to be treated just like items. player corpse cameras should maybe not move until they're ressurrected (their ghost is stuck, maybe)
- corpses: untie npcs from corpses immediately after creating them. npc is removed when corpse is created. corpse timer should be done on the map tick, and corpses should have a "numMapTicks" or some such that indicates their decay rate.
- bradley: Bradley cons should give HP if less than 50

# Quest/World Changes

- No XP gain past map cap (or, gain +1 to signify something is happening)
- Green NPCs should be able to take damage/die and be on a 5 minute respawn timer
- offes/deffes/etc should only be able to act on a certain type of item each, instead of allowing them to increase every item. they should also add upgrades to item upgrade slots maybe (?). removing these upgrades would destroy them

# Thief Stealth

- Thieves can generally be seen by things above their level. The new `stealth` attribute increases the level at which you can't be seen. `perception` increases your "sight level" by 1
- Thieves use stealth to hide, new stat
- buff with a timer (based on stealth value, + some arbitrary thief value)
- slowly goes down and increases in speed as things can see you
- leaving stealth will slowly regen it to full (maybe requires a hidden/bar value instead of buff)
- hide is a learned skill; all classes get a unique "skill" they can learn (conj, rest, thievery, ???); something has to get cut display-wise
- some skills can boost stealth to stay hidden longer
- some skills can lower stealth so you can combo to do damage, then regen
- some skills can consume stealth to do more damage

# Warrior Stamina

- Warriors use stamina to cast skills

# Open World Bosses

- Defeating an open world boss should impact the world somehow (different spawns, safer areas, npc chatter that refers to killers, etc) 
- Bosses should have a rare spawn that spawns 1% of the time. 
- Bosses have attributes (frustrated, strong, etc) that give them random bonuses at spawn. Can be stats, skills, etc. But not gear. 

# UI

- Singular inventory menu with tabs (should be an option to toggle on to consolidate belt/sack/pouch into one menu)
- add Faction reputation window
- buffs/debuffs should popup text in lower left of map (similar to WoW +Effect messages)
- tooltips for macros should be live updating and more specific (hit X with a bolt of magic for Y-Z damage)
- macro pragma to have a tooltip show up for a spell with a customized description of the spell (#spell Magic Bolt would bind it to "magic bolt" and its icon if desired)
- directional casting: click to target a spot
- merge skills, stats, tradeskills onto a generic "character" view (the one with the paperdoll) [kinda like the wow character screen]

# AI

- enemies without a target should only move one tile at a time

# Reputation

- get reputation rewards from npcs based on faction standing, including recipes

# Tradeskills

all tradeskills will have recipes now, which can be found and learned as skill goes up
 
pick 2 of 8
 
tradeskills:
 
- alchemy
 
unchanged. uses flowers and other resources to make potions
 
unique craft: potions
self craft: refillable flask with bonus to class stat
 
- forging/survival/gathering (not sure on name)
 
used to create ingots used by other trade skills
can tan creatures that can't otherwise be tanned
rare chances to get more resources from nodes
 
- runewriting
 
craft trait scrolls from ink + paper - can learn to create if the scroll is consumed
 
eventually, rare ink drops or is crafted from flowers
 
unique craft: skill scrolls
self craft: unique skill scrolls
 
- enchanting
 
create bricks that get slotted into items - enchanting brick + gem
create weapons of types: staff, wand, totem, etc
 
unique craft: enchant bricks
self craft: unique enhancement
 
- metalworking
 
create armor of types: main armor (heavy armor, heavy helms, heavy claws, heavy boots)

recipe list / trainer recipes list based on skill level (lots of rare drops for recipes)

level up like normal, show skill bar in recipe list with % to level

show recipes that no longer give any skill

add a "practice" recipe that consumes different materials based on your current skill level, and just increases skill a nominal amount (old: salvage molds / sell molds for coin so they aren't just thrown away?)

new recipe drops can be things like X, but with +1 random stat (etc)

take recipe ingredients from bags

each craft tradeskill has an item they need to talk to (anvil, fountain, something) and clicking the npc box for it opens the tradeskill window

# Chat
- option to have timestamps for chat window

# GM Commands

- GM controls to toggle respawn speed, gold gain, etc. 
- GM command to update content needs to pull new content and re-hash it (no more cache, no more storing it in DB)

# Premium

- material pouch silver purchase (auto move materials from sack to material bag)

# Achievement system

- add one w/ points that can be used for stuff

# Player Analytics Tool

- figure out the most common encrust patterns, gems, and how many a player uses of each
- figure out the most common rune scroll patterns and how many a player uses of each
- anomaly detector

# Mod Tools

- boot server to specific character/map for quick testing