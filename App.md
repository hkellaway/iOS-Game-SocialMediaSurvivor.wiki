# App Design Document

## Table of Contents
  * [Description](#description)
    * [Purpose](#purpose)
  * [Architecture](#architecture)
    * [Design](#design)
    * [Classes](#classes)
  * [Milestones](#milestones)
    * [Milestone 1](#milestone-1)
    * [Milestone 2](#milestone-2)
    * [Milestone 3](#milestone-3)
    * [Milestone 4](#milestone-4)
    * [Milestone 5](#milestone-5)
    * [Milestone 6](#milestone-6)

---

### Description

#### Purpose

The Refugre Restrooms app is a complement to the Refugre Restrooms web application - a resource that allows transgender, intersex, and gender non-conforming individuals to find and tag safe and accessible restrooms. While the web application is functional, a mobile application could serve as a more natural experience to tag and find restrooms on-the-go.


[Back to top ^](#)

---

### Architecture

#### Design

* Attached is the first mockup for the app screens: [Mockup V1] (https://github.com/mgwu-students/harlan-kellaway/raw/master/Images/app-mockup-v1.tiff)
* The mockup was run by the creator of refugerestrooms.org - she indicated she'd like the Details scene (when a bathroom is selected) to look more like the screen on this thread: https://github.com/RefugeRestrooms/refugerestrooms/issues/20 [(Image)] (https://github.com/mgwu-students/harlan-kellaway/raw/master/Images/app-details-scene1.jpeg)

#### Classes

Navigation will be handled through a *Tab Bar Controller* with 3 options: Map, Search, Settings

* ```RRMapViewController``` - displays a map with pins around your location or the last location you search if Location Services are disabled
* ```RRAddViewController``` - displays a simple form for adding a new restroom to the map
* ```RRSearchViewController``` - provides a search box and table view of results
* ```RRDetailsViewController``` - displays the detils of any pin double-tapped or a search result tapped [(Image)] (https://github.com/mgwu-students/harlan-kellaway/raw/master/Images/app-details-scene1.jpeg)
* ```RRSettingsViewController``` - displays the settings a user has the option to change (e.g. Location Services being enabled)

[Back to top ^](#)

---

### Milestones

Minimum Viable Product: 

#### Milestone 1 

_07/11/2014 - 07/11/2014_

* Create placeholder assets for Main Menu and Gameplay screens
* Create layout for Main Menu and Gameplay screens in SpriteBuilder
* Implement main tapping interaction for user on ```SocialMediaStatus``` actions
* Link clicking to level of popularity meter

#### Milestone 2

_07/14/2014 - 07/18/2014_

Goal: Finish a playable build

* Implement generation of ```SocialMediaStatus``` content based on tasks
* Implement connection of ```PopularityMeter``` level to user interaction with ```SocialMediaStatus```es
* Implement simple Inbox to remind user of daily tasks
* Implement Game Over state triggered by ```PopularityMeter``` falling below a certain threshold by the end of the day
* Implement generation of daily tasks
* Implement scrolling of ```SocialMediaStream```

#### Milestone 3

_07/21/2014 - 07/25/2014_

* Finish and polish ```SocialMediaStatus``` user interaction and effect on ```PopularityMeter```
* Implement multiple days (i.e. levels) being configurable based on speed of ```SocialMediaStream```
* Implement ranking system for number of days completed successfully by user
* Consider implementing swipe-left and swipe-right for recirculate/favorite instead of button clicking
* Playtest!

#### Milestone 4

_07/28/2014 - 08/101/2014_

(7/28 - 8/1/2014)

Goal: Finish core gameplay

* Refine levels
* Look into status/sentence generators - and/or parsing Twitter
* Refine Screens further - Main Menu, Gameplay, Inbox, Progress Report, Restart
* Playtest!

#### Milestone 5

_08/04/2014 - 08/08/2014_

* Implement storyline around introduction of new social media applications
* Update Inbox scene to accommodate displaying tasks for multiple social media applications
* Determine what other polish is needed

#### Milestone 6

_08/11/2014 - 08/15/2014_

Goal: Finish polishing

* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible


[Back to top ^](#)
