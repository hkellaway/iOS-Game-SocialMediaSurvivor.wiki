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

Given what topics are trending for the day — re-circulate, favorite, block, and avoid the correct social media statuses (akin to re-tweeting, re-pinning, re-tumbling popular content) to maintain the social popularity of the company you work for. The social popularity of the company cannot fall below a certain threshold, or the player is fired.

#### Gameplay Mechanics

The gameplay centers around clicking the correct action (re-circulate, favorite, block (for spambots)) on ```SocialMediaStatus``` objects that are scrolling by; once a ```SocialMediaStatus``` object has exited the screen, the user has lost the opportunity to interact with that object. A meter will visually indicate to users how well the player is doing at correctly interacting with/avoiding ```SocialMediaStatus``` objects.

Additionally, users can click a button to head to another screen where the objectives for the level are listed - however, ```SocialMediaStatus``` objects will continue to scroll by and opportunities to increase popularity may be missed.

#### Level Design

Levels are focused around dealing with all of the ```SocialMediaStatus``` updates for the day — either re-circulating, favoriting, blocking, or simply avoiding interaction.

There are several ways that levels increase in difficulty over time:

  1. The ```SocialMediaStream``` where ```SocialMediaStatus```es are displayed will increase in speed each day
  1. ```SocialMediaStatus```es will have different levels of importance based on who is sharing them and if the content is Positive/Negative/Neutral
  1. Random rules are introduced in the course of the day - e.g. a new topic needs to be re-circulated
  1. Additional ```SocialMediaPlatform```s will be introduced (e.g. “Twitter” *and* “Pinterest”) that have different circumstances around what should be re-circulated/favorited/avoided

[Back to top ^](#)

---

### Technical

#### Scenes

* Main Menu (needs continue button to avoid level select when possible)
* Gameplay
* Inbox (this will list current tasks for the day and, in later levels, new tasks introduced mid-day)
* Progress Report (as each level is completed, stats and user progress towards next promotion is displayed)
* Restart (will display: Rank, option to share Rank on real-life social media, ability to restart the game)

#### Controls/Input

* Tap-based controls
* Tap ```SocialMediaStatus``` object (on recirculate/favorite/block as appropriate)
* Tap ```Inbox``` button to review daily tasks

#### Classes/CCBs

* Scenes
  * Main Menu
  * Gameplay
  * Inbox
  * Progress Report
  * Restart

* Nodes/Sprites
  * ```SocialMediaStream```
  * ```SocialMediaStatus```
  * ```SocialMediaStatusAction```
    * ```ReCirculate``` button
    * ```Favorite``` button
    * ```Block``` button
  * ```PopularityMeter```
  * ```TimeClock``` (displays how much time is left int he workday)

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
