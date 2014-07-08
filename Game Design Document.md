## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes/CCBs](#classesccbs)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective

Given what topics are trending for the day — re-circulate, favorite, and avoid the correct social media statuses (akin to re-tweeting, re-pinning, re-tumbling popular content) to maintain the social popularity of the company you work for. The popularity of the company cannot fall below a certain threshold, or the player is fired.

#### Gameplay Mechanics
[detail the game mechanics, do not include anything about theme/artwork]

The game uses normal platformer physics. A player can move, jump and climb. Enemies are killed by jumping on top of them. The world contains the player, enemies, platforms, and objects (e.g. bacon, keys, gates).

The player can rewind time (all the way to the start of the level). In early levels rewind can be used to undo mistakes. In later levels the game will introduce objects that are do not rewind. An example of this would be a key at the bottom of a pit the player cannot jump out of. The play jumps down to retrieve the key and then rewinds time -- the key will come back to the top of the pit with the player. This will allow for more variation in level creation.

#### Level Design
[describe what a typical level or puzzle would look like]

Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.

Since the controls rely on swipes and not a joystick like normal platformers, levels should be laid out horizontally. Levels should not force a player to backtrack. It is best to design levels so the player can flow through them without having to repeatedly stop.

[Back to top ^](#)

---

### Technical

#### Scenes
* [list the different scenes/screens used in the game]

* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

#### Controls/Input
[describe the control scheme used in the game]

* Swipe based controls
* Swipe left/right to move left/right
* Swipe up to jump
* Tap to cancel movement
* When near ladder, swipe up/down to climb
* Tap and hold to rewind time

#### Classes/CCBs
* Scenes
  * [list SpriteBuilder scenes used]
* Nodes/Sprites
  * [list SpriteBuilder nodes/sprites used]

* Scenes
  * Main Menu
  * Level Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy
  * WorldObject (abstract superclass)
    * Bacon
    * Keys
    * Gates

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

Minimum Viable Product: 10 rounds of play, of increasing difficulty and variable topics, are loaded consecutively. Clicking SocialMediaStatus buttons are linked appropriately to the level of the Popularity Meter.

#### Week 1 
(7/7 - 7/11/2014)
* [goals for the week]

* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
* Control scheme for player

#### Week 2
(7/14 - 7/18/2014) - _finishing a playable build_
* [goals for the week, should be finishing a playable game]

* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

#### Week 3
(7/21 - 7/25/2014)
* [goals for the week]

* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

#### Week 4
(7/28 - 8/1/2014) - _finishing core gameplay_
* [goals for the week, should be finishing all core gameplay]

* Refine levels -- playtest even more often!!
* Refine control scheme

#### Week 5
(8/4 - 8/8/2014)
* [goals for the week]

* Level select scene
* Determine what other polish is needed

#### Week 6
(8/11 - 8/15/2014) - _finishing the polish_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible


[Back to top ^](#)
