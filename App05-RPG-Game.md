# Game Description
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    
The app can be developed using C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  This video [The Best Games Made with MonoGame](https://www.youtube.com/watch?v=0S8pixXWqD0&ab_channel=AskGamedev) is a good introduction to the history of MonoGame.
If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)
[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     
Take a copy if this wiki page and come back from Easter with a selected game outline including a general description of the game and a list of specific features that match the original user requirements.   
You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this       
[App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) or     
[App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*
The game must be based on an Object-Oriented approach using at least three classes and containing the following basic general features.  You can use other languages such as Java or Python.
##  Features of my game
Absolutely! Here's the updated list, including the feature of the game ending when the character loses all their hearts:

1. Character Movement: The character can freely move in all directions across the screen, providing dynamic gameplay.
2. Shooting Mechanics: Players can shoot bullets at enemies, with successful hits resulting in enemy health depletion and eventual elimination.
3. Level Progression: The game consists of three levels, each with a set number of enemies. Background images change with each level to reflect new environments and challenges.
4. Game Completion: Successfully clearing all three levels leads to victory, signaling the end of the game.
5. Scoreboard Functionality: Players can save their scores on a scoreboard, allowing for competition and comparison with other players.
6. Restart Option: There's an option to restart the game, providing players with the opportunity to replay and improve their performance.
7. Audio Features: The game includes background music to enhance the atmosphere and explosion sounds to add excitement to gameplay.
8. Life System: The player's character starts with three hearts. Losing all three hearts results in the game ending.
9. Score Increment: Shooting enemies increases the player's score, rewarding accuracy and skillful gameplay.
10. Ammo Collection: Players can collect additional ammo bullets throughout the levels, ensuring they have enough firepower to tackle the increasing challenges.
11. Rocket Collection: Rockets can be collected as power-ups, allowing players to unleash devastating attacks on enemies for a limited time.
12. Health Collection: Health pickups are scattered throughout the levels, allowing players to replenish their character's health and stay in the fight longer.
13. Shield Collection: Shield power-ups can be collected, providing temporary protection from enemy attacks and reducing damage taken.
# Game Analysis & Design

## Game Use Case Diagram 

![app05uml](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/97670751-82bd-4ce3-bd53-501237181fbe)


## Use Case Descriptions 
| Use Case          | Description                                                                                                         |
|-------------------|---------------------------------------------------------------------------------------------------------------------|
| Start Game        | Initiates the game, loading the first level and player's starting parameters.        |
| Exit Game               | Allows the player to exit the game at any time.                      |
|  Game Loop             | Controls the main game loop, including player movement, shooting, and enemy behaviour.       |
| Level 1          |  Represents the first level of the game.          |
| Level 2          | Represents the second level of the game.        |
| Level 3          | Represents the third level of the game. |
| Complete Level |  Occurs when the player successfully eliminates all enemies in a level.       |
| Game Over | Happens when the player's health reaches zero, indicating the end of the game.    |
| Win Game  | Triggered when the player completes all three levels successfully.                |
| Save Score | Allows the player to save their score after completing the game.                  |
| Play Again | Allows the player to start a new game after winning or losing.                   |
## Game Class Diagram 

![Untitled Diagram-Page-28 drawio](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/774b9de5-3795-4dba-b43e-82dcb828c8a6)



## Game Class Diagram 


*Sprites Inheritance: This must be reverse engineered after coding is completed*

# Game Testing


## Screen Shots
*At least 4 screen shots Game start, middle and end

Start:

![App05StartScreen](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/03e0c54a-96ce-46e1-a2b5-013b5c59d7bc)

level 1:

![App05LevelOne](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/0434076b-e5b8-4a37-bf82-f06767dd83ee)


level 2:

![App05LevelTwo](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/ac353860-2e54-490e-a460-797eef351976)


level 3:

![App05LevelThree](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/cbfd4fac-c1d6-4533-b48f-4163015abc75)


game over:

![App05GameOver](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/c939fed0-39cd-414c-af2e-82e9b46ec45c)


Win:

![App05Won](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/3aacf353-2882-4ea0-ac4e-4ddeac284db2)



Live Demo 

Win:


https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/cc047209-cce1-40fb-9d58-789b0c069887



Lose:



https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/397264e7-dc09-4182-a66e-1a8b6485044c


# Game file link
https://drive.google.com/drive/folders/1OviCrl6FoxrgccHcvPtmrbRuMRLSAThL?usp=sharing


# Evaluation
*The student should add five limitations or useful extensions that could be added to the application*

Absolutely, here's the revised version:

To make the game even better, we could add more types of bad guys with different tricks and make big boss fights at the end of each level. Also, putting in extra power-ups like speed boosts or special shields could make things more interesting. It would be awesome to let friends play together too, either helping each other or competing in multiplayer mode. Plus, we could save players' scores in a database when they make it onto the leaderboard and letting players change how their character looks or gets stronger. That way, everyone can have more fun playing the game their own way. 

