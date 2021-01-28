# App06: Zuul Game Console Application
## Description (10 Marks)

## Introduction
An ancient dragon Femto: The eternal has been awoken ready to destroy the city. You wake up in a dusty cave set with the objective of exploring to defeat the dragon. Many treacherous beasts will stand in the way and sacrifice their lives for the dragon, however you will overcome your fears and become a hero.

## Objective
Your objective is to search every room and look for the items that will assist you in defeating Femto: The eternal. On your journey you will encounter several other entities that you will engage in combat with and have to overcome first. 

You have 3 stats that will be utilised during combat:
1. Health - Absorbs enemy entity damage.
2. Damage - Hurts enemy entities (necessary in order to defeat them)
3. Energy - Energy is required when using your combat commands, Attack uses 20 energy and defending uses 10 energy.

## Items
1. Sword - The sword increases outgoing damage to 35
2. Armour - Armour increases health to 200
3. Dragonsbane - Reduces Femto: The eternals health and fighting power drastically.

## Game Commands
1. help - lists the available game commands.
2. go north, east, south, west - used to move throughout the map in each direction.
3. search - searches the room you are currently in for items.
4. quit - terminates the program.

## Combat Commands
1. Attack - Deals 10 outgoing damage when in combat.
2. Defend - Halves incoming damage and increases health by 20.
3. Rest - Restores energy to 100.
4. Use - After equipping Dragonsbane, you can Use it in combat whilst fighting the dragon.

## Map
![Map](https://github.com/JamieChopra/App06-Zuul2/blob/main/Design%20for%20game.png)

## GitHub Repository
https://github.com/tvall43/open-adventure   

## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Example of Game Requirements
Out game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
### Item List
1. Tennis racquet
2. Ball can't be picked up without having a tennis racquet.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06-classes.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*