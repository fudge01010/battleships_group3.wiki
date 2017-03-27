# File descriptions #

This document outlines all of the files assosciated with the battleships project, and what they do / provide to the overall project.

At the beginning of the project, the file tree looks like:

    C:.
    |   build.sh
    |   clean.sh
    |   run.sh
    |   
    +---bin
    |   \---Debug
    |       |   [debug files]
    |       \---Resources
    |           [a copy of *Resources* folder]    
    |                   
    +---lib
    |   |   [misc library files to run project]
    |           
    +---Resources
    |   |   highscores.txt
    |   |   SwinGame.icns
    |   |   SwinGame.ico
    |   |   
    |   +---animations
    |   |       splash.txt
    |   |       startup.txt
    |   |       
    |   +---bundles
    |   |       FileDialog.txt
    |   |       splash.txt
    |   |       
    |   +---fonts
    |   |       arial.ttf
    |   |       cour.ttf
    |   |       ffaccess.ttf
    |   |       maven_pro_regular.ttf
    |   |       
    |   +---images
    |   |       deploy.jpg
    |   |       deploy_button_hl.png
    |   |       deploy_dir_button_horiz.png
    |   |       deploy_dir_button_vert.png
    |   |       deploy_play_button.png
    |   |       deploy_randomize_button.png
    |   |       discover.jpg
    |   |       explosion.png
    |   |       fdFile.png
    |   |       fdFolder.png
    |   |       FileDialog_Active.png
    |   |       FileDialog_Background.png
    |   |       FileDialog_Inactive.png
    |   |       FileDialog_Scroll.png
    |   |       FileDialog_ScrollSmall.png
    |   |       loader_empty.png
    |   |       loader_full.png
    |   |       main_page.jpg
    |   |       ship_deploy_horiz_1.png
    |   |       ship_deploy_horiz_2.png
    |   |       ship_deploy_horiz_3.png
    |   |       ship_deploy_horiz_4.png
    |   |       ship_deploy_horiz_5.png
    |   |       ship_deploy_vert_1.png
    |   |       ship_deploy_vert_2.png
    |   |       ship_deploy_vert_3.png
    |   |       ship_deploy_vert_4.png
    |   |       ship_deploy_vert_5.png
    |   |       splash.png
    |   |       SplashBack.png
    |   |       Swinburne.jpg
    |   |       SwinGameAni.jpg
    |   |       SwinGameAni.png
    |   |       
    |   +---panels
    |   |       FileDialog.txt
    |   |       
    |   \---sounds
    |           error.wav
    |           hit.wav
    |           horrordrone.mp3
    |           lose.wav
    |           sink.wav
    |           SwinGameStart.ogg
    |           SwinGameStart.wav
    |           watershot.wav
    |           winner.wav
    |           
    +---src
    |   |   DeploymentController.vb
    |   |   DiscoveryController.vb
    |   |   EndingGameController.vb
    |   |   GameController.vb
    |   |   GameLogic.vb
    |   |   GameResources.vb
    |   |   GameState.vb
    |   |   HighScoreController.vb
    |   |   MenuController.vb
    |   |   UtilityFunctions.vb
    |   |   
    |   \---Model
    |           AIHardPlayer.vb
    |           AIMediumPlayer.vb
    |           AIOption.vb
    |           AIPlayer.vb
    |           AttackResult.vb
    |           BattleShipsGame.vb
    |           Direction.vb
    |           ISeaGrid.vb
    |           Player.vb
    |           ResultOfAttack.vb
    |           SeaGrid.vb
    |           SeaGridAdapter.vb
    |           Ship.vb
    |           ShipName.vb
    |           Tile.vb
    |           TileView.vb
    |           
    \---tmp

## Root directory ##
 
`build.sh, clean.sh, run.sh`  
These are the three bash scripts that build the project, clean the output build directory, and run the project with the correct flags.

### Resources ###

#### root ####

`highscores.txt`  
The text file where highscores are saved.

`Swingame.icns, Swingame.ico`  
The icon files for swingame to include in the generated program.

#### animations ####
`splash.txt, startup.txt`  
The text file describing how to animate the splashscreen and startup for the battleships program.

#### bundles ####
`FileDialog.txt`  
The describing file for the open file dialog.

`splash.txt`  
bundle description file for the splash screen layout.

#### fonts ####
`arial.ttf, cour.ttf, ffaccess.ttf, maven_pro_regular.ttf`  
the true-type fonts that the program uses.

#### images ####
`*_button*.png`  
png image-maps of some of the clickable button objects.

`deploy.png, discover.png`  
The background for "deploying" your ships, then for "discovering" the opponents during gameplay.

`explosion.png`  
animation image-map for the explosion upon hit.

`fdFile, fdFolder, FileDialog*.png`  
The file dialog and respective images for the saving and loading of games and highscores.

`main_page.jpg, SplashBack.png`  
The loading main-page and loading splash screen for the game.

`ship_1*.png`  
The image assets for the deployed battleships.

`splash.png`  
animation image-map for the splash effect upon miss.

`SwinGameAni.png, SwinGameAni.jpg`
Two animation image-maps for the animated logos.1

#### panels ####

`FileDialog.txt`  
Text file containing code instructions of how to lay out the file dialog box, and where to load and place assets in it.

#### sounds ####
`error.wav`  
Error sound for incorrect file or ship placement.

`hit.wav`  
hit sound effect for when a shot is successful.

`horrordrone.mp3`  
alarm droning sound for when the game is starting. //TODO confirm

`lose.wav`  
Sound effect to be played upon losing the game.

`sink.wav`  
sink sound effect played when a ship is fully struck and sunk.

`Swingame*.*`  
Sound effects for the splash loading screens.

`watershot.wav`
sound effect for when a missile misses a ship and strikes the water.

`winner.wav`  
sound effect for when you sink all the opponents ships and win the game.

### src ###

`DeploymentController.vb`  
The DeploymentController controls the players actions during the deployment phase.

`DiscoveryController.vb`  
The battle phase of the game is handled by the DiscoveryController.

`EndingGameController.vb`  
The EndingGameController is responsible for managing the interactions at the end of a game.

`GameController.vb`  
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

`GameLogic.vb`  
The GameLogic is responsible for opening the window, loading resources, playing the music, and handling the user input, until the window close is requested.

`GameResources.vb`
This file is responsible for keeping a map of all the resources and images used in the game, and returning them when called by their indexing functions.

`GameState.vb`  
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

`HighScoreController.vb`  
Controls the displaying and collecting of high score data, and saving it to a file.

`MenuController.vb`  
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

`UtilityFunctions.vb`  
This includes a number of utility methods for drawing and interacting with the Mouse.

#### model ####

`AIHardPlayer.vb`  
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

`AIMediumPlayer.vb`  
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

`AIOption.vb`  
The wrapper for all the different AI level models.

`AIPlayer.vb`  
The AIPlayer is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

`AttackResult.vb`
Model to return the result of if an attack hit or missed.

`BattleshipsGame.vb`  
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

`Direction.vb`  
Model to enum directions a ship can be placed.

`ISeaGrid.vb`  
This grid defines the read-only interface of a grid. this allows each player to see and attack their opponents grids.

`Player.vb`  
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

`ResultOfAttack.vb`  
The model for the result of an attack, i.e. hit, missed, destroyed ship, already shot there, last shot all ships killed.

`SeaGrid.vb`  
The grid upon which the ships are deployed. The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

`SeaGridAdaptor.vb`  
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

`Ship.vb`  
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed. Deployment information is supplied to allow ships to be drawn.

`ShipName.vb`  
The names of all ships in the game.

`Tile.vb`  
Tile knows its location on the grid, if it is a ship and if it has been shot before.

`TileView.vb`  
The values that are visible for a given tile.