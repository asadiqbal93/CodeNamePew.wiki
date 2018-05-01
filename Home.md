# Team and Title Details
Lee Hon Meng / 
Asad Iqbal / 
Kho Wen How / 
Sim Sze Min / 
Goh Wei Ying /
![](pewpew.png)

***
# Overview of the Gameplay
In the distant future, earth's existence is threatened by the impending assault of a large alien fleet, hell bent on solar domination for their own nefarious needs. When all hope seems lost, one person steps up and takes the mantle to pilot the great AlienBuster5000, equipped with the deadliest of weapons in order to expel the scourge of alien invaders. It is up to you, the player, to helm the role of Captain Iqbal Gohsim Kholee, and save the world from its demise in the hands of alien scum!

The game is a retro styled, fixed shooter, inspired by the great hit of 1978 called "Space Invaders", an arcade video game created by Tomohiro Nishikado, manufactured and sold by Taito in Japan and was later licensed in the US by Midway. It began as an arcade game and was subsequently re-released on multiple platforms. This game was very successful upon release and was one of the great pillars that expanded the gaming industry globally during the Golden age of arcade video games. Space Invaders is now a cultural icon - with the pixelated aliens in particular.

The target platform for our game is the PC, as it is the most common game peripheral in the world. Our game is also light and doesn't require much hardware prowess to run smoothly. It's visual style is heavily inspired by Space Invaders but with a modern twist, while offering almost the same gameplay that made Space Invaders so successful. The audio style is also retro based with a modern accent. This game is an homage to a legend in the gaming industry, a great forefather to thousands of games made after, inspired by it - a true gaming icon.

***
# Game Screens and Flow

![](wiki/flow.png)

![](wiki/if1_beforeStart.png)

The current state of the game is very basic, and as such there is really only one main screen to show at the moment. All gameplay takes place on this screen.

***
# User Interface
![](wiki/if1_beforeStart.png)

This is the initial interface of the game that pops up once the player opens the executable file. At the top left corner, the score and the wave of current stage will be recorded here, whereas the lives of the player is recorded at the top right corner. The difficulty of the game will increase after each stage the player wins. The game will start immediately after the player press S key.

![](wiki/if2_start.png)

Once the player start the game, the aliens will keep moving left and right and at the same time shooting down lasers. The player has to control the spaceship at the bottom to avoid be shot by the aliens. Also, the player has to shoot them with his own laser cannon using SPACEBAR to defeat them.

![](wiki/if3_shot.png)

When the spaceship get shot by the aliens, his spaceship will show some animation as shown in the image above indicating it is destroyed, then the lives of the player will decrease 1.

![](wiki/if4_gameOver.png)

This game over interface will show up when the player used up all the lives given.

![](wiki/if5_enemyMoveDown.png)

The aliens from above will move closer to the spaceship as the game proceed on in a period of time.

***
# Gameplay

***
# Assets
## Images
1. bug1.png
2. bug2.png
3. bug3.png
4. bug4.png
5. flyingsaucer1.png
6. flyingsaucer2.png
7. flyingsaucer3.png
8. flyingsaucer4.png
9. satellite1.png
10. satellite2.png
11. satellite3.png
12. satellite4.png
13. spaceship1.png
14. spaceship2.png
15. spaceship3.png
16. spaceship4.png
17. star1.png
18. star2.png
19. star3.png
20. star4.png
21. player.png
22. boss1.png
23. boss2.png
24. boss3.png
25. boss4.png
26. GameOver.png
27. gameOver_buttons.png
28. gameOver_score.png
29. GameUI.png
30. main.png
31. pauseInterface.png
32. scoreboardMenu.png
33. mute.png
34. unmute.png

## Sound files
1. explosion.wav
2. gameover.wav
3. invaderkilled.wav
4. shoot.wav
5. Mainmenu.wav


***
# Files
Main Folder:
- Lab 3 - Invaders.sln: Main project file.
- _config.yml: To set the theme, jekyll-theme-hacker.
- readme.md: A readme file, updated with instructions.

Lab 3 - Invaders Folder:
- Direction.cs: Controls the player's movements in the game.
- Form1.cs: Controls the start or reset of the game.
- Game.cs: Handles setting the start parameters of the game; setting the score and wave to 0, and the Livesleft to 5. It also handles the shooting, animation, etc.
- Invader.cs: Handles the code of the Invaders (enemies) such as their movements, spawn, etc.
- Playership.cs: Handles the code of the player's ship such as their movements, spawn, etc.
- Program.cs: The main start point of the application.
- ShipType.cs: Lists the different types of ships for both the player and enemy.
- Shot.cs: Handles the shooting functions in the game.
- Star.cs: Creates a star.
- Stars.cs: Creates the stars in the background using Star.cs.
- UserInterface.cs: Handles the code for the user interface of the game.
- Alien.cs: Handles the code for the boss.

Resource Folder:
- Contains the images and sprites used for the game. Now, sound files too.

***
# List of Functional Issues
As of now, the game is still in a very young state, with many functional issues discovered and maybe more to be discovered in the future. However, as of now the functional issues are as follows.

- The shooting in game is still dissatisfactory, slow and buggy. (Fixed)
- The game is too plain, it is simply too repetitive and lacks any form of a challenge or proper levels in-game.
- The game gives too many lives at the start, without the option of increasing or decreasing the difficulty, the game is too easy to beat.
- The enemies movements in game are too linear and slow.
***
# Extensions, Ideas and Features

[Extensions, Ideas and Features Trello Board](https://trello.com/b/gpzDwlcB)

The ideas we have to further improve and add on to the base game can be found here. Since this list may change over time as we figure things out, we decided to link this wiki to the Trello board instead of providing a static screenshot.

***

# Recent Updates
As of 10/4/2018:
Enhancements:
- Randomized enemy movement
- Added Start menu
![](wiki/Main_Menu.png)
- Performed UI update
![](wiki/UI_Update.png)
- Added sound in game
- Added Scoreboard
![](wiki/Score_Board.png)
![](wiki/ScoreBoard.PNG)
- Added Game Over screen
![](wiki/GameOver_Screen_2.png)
- Added pause and resume function to the game
![](wiki/Pause_Resume.PNG)
- Added Boss images
![](wiki/boss1.png)

As of 1/5/2018:
Enhancements:
- Added new sprites
Bug:
![](wiki/bug1.png)
Flying Saucer:
![](wiki/flyingsaucer1.png)
Star:
![](wiki/star1.png)
Satellite:
![](wiki/satellite1.png)
Spaceship:
![](wiki/spaceship1.png)
Player:
![](wiki/player.png)

How they look in game:
![](wiki/updated_sprites.PNG)

- Added boss level in game
![](wiki/boss_level.PNG)


Bug fixes:
- Fixed bullets fire limit for player
- Fixed player bullets not disappearing
- Synchronizing the mute button on the Main Menu to disable Main Menu music
- Redirect the player to the Main Menu or Scoreboard after defeat
