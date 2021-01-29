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
https://github.com/JamieChopra/App06-Zuul2  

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
| 01 | Search starting Room  | "search" in Starting Room | Pick up sword | "You have found a sword." | |    
| 02 | West from Cave dwelling | "go west" from Cave dwelling | There is no door | "There is no door!" | |    
| 03 | South from Cave dwelling | "go south" from Cave dwelling | Entered combat with Looting Bandits | "You have entered combat with Looting Bandits"| |   
| 04 | Attack Looting Bandits  | "Attack" in combat | Looting Bandits die | "You have defeated Looting Bandits" | Score also increases by 100 |    
| 05 | East from Looting Bandits | "go east" from Looting Bandits | You are now in Groggs lair |"You are in a room containing a foul odour with bones littered around."| |    
| 06 | East from Groggs Lair | "go east" from Groggs lair | Entered combat with Grogg | "You have entered combat with Grogg: King of Trolls" | |  
| 07 | Attack Grogg: King of Trolls | "Attack" in combat | Groggs health decreases by 35 | "Grogg: King of Trolls health = 65" (decreased by 35) | |    
| 08 | Defend | "Defend" in combat | Groggs damage is halved and player healed for 20 | Grogg deals 5 damage (half), player health increases by 20 | |    
| 09 | Rest | "Rest" in combat | Players energy is restored to 100 | "Player energy = 100" | |  
| 10 | Attack Grogg until he dies  | "Attack" in combat | Prints message stating that Grogg has died |"You have defeated Grogg: King of Trolls"| Score increases by 100 |    
| 11 | North from Grogg: King of trolls | "go north" Grogg: King of trolls | You have now entered Groggs treasure room |"You are in Groggs treasure room."| |    
| 12 | Search Groggs treasure room | "search" in Groggs treasure room | Found armour | "You have found armour" | |  
| 13 | West from Looting Bandits | "go west" from Looting Bandits | Now standing in the temple of the chosen | "You are outside a temple." | |    
| 14 | South from Temple of the chosen | "go south" from Temple of the chosen | Now in combat with Femtos disciples |"You have entered combat with Femtos Disciples"| |    
| 15 | Kill Femtos Disciples | "Attack" Femtos Disciples | You have defeated Femtos disciples | "You have defeated Femtos Disciples" | Score increases by 100 |  
| 16 | West from Femtos disciples  | "go west" from Femtos disciples | Entered combat with Roman: The head disciple | "You have entered combat with Roman: The Head Disciple" | |    
| 17 | Kill Roman: The head disciple | "Attack" Roman: The head disciple | Defeated Roman: The head disciple |"You have defeated Roman: The Head Disciple"| Score increases by 100 |    
| 18 | West from Roman: The head disciple | "west" from Roman: The head disciple | Now in femtos lair | "You are in the room used to summon Femto: the eternal." | |  
| 19 | Search Femtos Lair  | "search" Femtos lair | Found dragonsbane | "You have found Dragonsbane" | |    
| 20 | South from Femtos disciples | "go south" from Femtos disciples | Combat with samithius | "You have entered combat with Samithius: The God Forger" | |    
| 21 | Kill Samithius | "Attack" Samithius | You have defeated Samithius | "You have defeated Samithius: The God Forger" | Score increases by 100 |  
| 22 | Use Dragonsbane on femtos | "Use" in Femto: the eternal room | Femtos health decreases from 500 to 100 | "Femto: The Eternal health = 100" | |    
| 23 | Kill Femto: The eternal | "Attack" Femto: The eternal | Prints end screen message and final score | "Congratulations, you have defeated the dragon femto and have saved the kingdom" | Final Score: 500 |  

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

1. An improvement that would greatly benefit the game is a printable map listed as a command, this would prevent the necessity of opening the wiki and looking at the image whilst navigating throughout the map whilst playing the game.

2. To further the performance of the game the addition of new items and rooms could be implemented, items such as a key could be discovered in a different room, the key item would have to be used to unlock the door to Femto: The eternal and without the key you could not engage in combat with him.

3. In the future the game could be developed into a 2D game with movement keys, this would produce a visual representation for the users to enjoy, the graphics could be created via pixel art and fight interaction could be similar to how a Pokemon game works.

4. An energy gauntlet item could be added to the game in which increases your base energy from 100 to 200, this would help the user when in combat as they will not be required to use the 'Rest' combat command whilst fighting the larger bosses.

5. A method could be added to the command list in which prints your current position on the map, this would prevent confusion from the user when navigating through the semi-complex map that has been created. It will also assist the user with becoming familiar with the map to encourage the user to replay the game.