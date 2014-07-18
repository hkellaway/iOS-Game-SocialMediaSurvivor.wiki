# Game Design Document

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

The gameplay centers around clicking the correct action (re-circulate or favorite) on ```SocialMediaStatus``` objects that are scrolling by; once a ```SocialMediaStatus``` object has exited the screen, the user has lost the opportunity to interact with that object. A meter will visually indicate to users how well the player is doing at correctly interacting with/avoiding ```SocialMediaStatus``` objects.

Additionally, users can click a button to check their ```Inbox``` to remind themselves what objectives are listed for that Level - however, ```SocialMediaStatus``` objects will continue to scroll by and opportunities to increase popularity may be missed.

#### Level Design

Levels are focused around dealing with all of the ```SocialMediaStatus``` updates for the day — either re-circulating, favoriting, blocking, or simply avoiding interaction. The day consists of a set amount of seconds (currently 30).

There are several ways that levels increase in difficulty over time:

  1. The stream where ```SocialMediaStatus```es are displayed will increase in speed each day
  1. Random rules are introduced in the course of the day - e.g. a new topic needs to be re-circulated
  1. Additional ```SocialMediaPlatform```s will be introduced (e.g. “Twitter” *and* “Pinterest”) that have different circumstances around what should be re-circulated/favorited/avoided
  1. ```SocialMediaStatus```es will have different levels of importance based on who is sharing them and if the content is Positive/Negative/Neutral

[Back to top ^](#)

---

### Technical

#### Scenes

* Main Menu (needs continue button to avoid level select when possible)
* LevelIntro (will list current tasks for the day)
* Gameplay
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
  * ```SocialMediaStatus```
  * ```PopularityMeter```
  * ```Clock``` (displays how much time is left int he workday)
  * ```Inbox``` (displays ```Trends``` for the day; can be pulled up anytime while in ```Gameplay```
  * ```Trend``` (displays text to remind user what should be re-circualatd/favorited)

[Back to top ^](#)

---

### MVP Milestones

Minimum Viable Product: 10 rounds of play, of increasing difficulty and variable topics, are loaded consecutively. Clicking SocialMediaStatus buttons are linked appropriately to the level of the Popularity Meter.

#### Week 1 

_07/11/2014 - 07/11/2014_

* Create placeholder assets for Main Menu and Gameplay screens
* Create layout for Main Menu and Gameplay screens in SpriteBuilder
* Implement main tapping interaction for user on ```SocialMediaStatus``` actions
* Link clicking to level of popularity meter

#### Week 2

_07/14/2014 - 07/18/2014_

Goal: Finish a playable build

* Implement generation of ```SocialMediaStatus``` content based on tasks
* Implement connection of ```PopularityMeter``` level to user interaction with ```SocialMediaStatus```es
* Implement simple Inbox to remind user of daily tasks
* Implement Game Over state triggered by ```PopularityMeter``` falling below a certain threshold by the end of the day
* Implement generation of daily tasks
* Implement scrolling of ```SocialMediaStream```

#### Week 3

_07/21/2014 - 07/25/2014_

* Finish and polish ```SocialMediaStatus``` user interaction and effect on ```PopularityMeter```
* Implement multiple days (i.e. levels) being configurable based on speed of ```SocialMediaStream```
* Implement ranking system for number of days completed successfully by user
* Consider implementing swipe-left and swipe-right for recirculate/favorite instead of button clicking
* Playtest!

#### Week 4

_07/28/2014 - 08/101/2014_

(7/28 - 8/1/2014)

Goal: Finish core gameplay

* Refine levels
* Look into status/sentence generators - and/or parsing Twitter
* Refine Screens further - Main Menu, Gameplay, Inbox, Progress Report, Restart
* Playtest!


#### Week 5

_08/04/2014 - 08/08/2014_

* Implement storyline around introduction of new social media applications
* Update Inbox scene to accommodate displaying tasks for multiple social media applications
* Determine what other polish is needed

#### Week 6

_08/11/2014 - 08/15/2014_

Goal: Finish polishing

* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible


[Back to top ^](#)
