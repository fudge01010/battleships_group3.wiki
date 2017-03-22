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

## Resources ##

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
