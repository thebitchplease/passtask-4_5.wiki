Teams
Game Name: Battleship

Team member: Neil Dedhia, Alex Haider

## Overview screens and flow
Battleship (also Battleships or Sea Battle) is a guessing game for two players. It is known worldwide as a pencil and paper game which dates from World War I. It was published by various companies as a pad-and-pencil game in the 1930s, and was released as a plastic board game by Milton Bradley in 1967.

## Gameplay:
You get a map of the sea (divided into rows and columns) where you have to place your ships. Similarly your opponent will also get a map of the sea where he/she will place his/her ships.

Once the ships are placed, you will be asked if you want to start the match.

When you start, the first turn will be given randomly between you or your opponent.

The task is to find out where your opponent has placed his or her ship.

If you correctly guess a row-column coordinate there a part of the ship lies, you get another chance.

If you are unable to pin point the grid, the turn goes to your opponent.

The game will continue until one of you correctly uncover all the ship of the opponent.

The score will be based on the accuracy of your guess, i.e. the number of accurate guess/number of guess.

## User Interface:
The screens present on Battleship include four grids, two for each player. The grids are in a square shape with 10×10 small squares in the grid. These 10x10 individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid the player records his/her own shots.


# List of files
## Folders
* bin (includes necessary files after building and store the exe file)
* lib (dll files are mostly stored here)
* Resources (contains all the resources required including fonts,animations,bundles,images,panels and sound)
* src (contains all the source code)
* build (script to build the program)
* clean (clean the build/temp files)
* contributors (has information onto the contributors)
* README (contains message for the user) *run (script to run the program after building it)

## \src
* DeploymentController (controls the player action during deployment phase)
* DiscoveryController (handle the actions of player during game phase)
* EndingGameController (output the end game screen)
* GameController (manage user input and display the current state of the game)
* GameLogic (main program)
* GameResources (stores all the resources file)
* GameState (an enum file consisting of 8 type)
* HighScoreController (control and display high score)
* MenuController (handles the ui interaction for main menu,setting menu)
* UtilityFunctions (contains method for drawing and interaction with the mouse)

## \src\Model
* AIHardPlayer (contains implementation of hard AI)
* AIMediumPlayer (contains implementation of medium AI)
* AIOption (enum of AIOption)
* AIPlayer (contains implementaion of AI)
* AttackResult (output result after every shots)
* BattleShipsGame (control the game flow)
* Direction (enum of Direction)
* ISeaGrid (an interface that hold signature to display and allow player to shoot on the grid)
* Player (contains implementation of player)
* ResultOfAttack (enum of ResultOfAttack)
* SeaGrid (is the grid which the ships were deployed)
* SeaGridAdapter (mask the position of the ship)
* Ship (contains details about the ship)
* ShipName (enum of ShipName)
* Tile (knows its coordinate and state)
* TileView (enum of TileView)