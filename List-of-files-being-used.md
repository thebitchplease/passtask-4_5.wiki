
## Folders
1) bin (includes necessary files after building and store the exe file)
2) lib (dll files are mostly stored here)
3) Resources (contains all the resources required including fonts,animations,bundles,images,panels and sound)
4) src (contains all the source code)
5) build (script to build the program)
6) clean (clean the build/temp files)
7) contributors (has information onto the contributors)
8) README (contains message for the user) *run (script to run the program after building it)

## \src
1) DeploymentController (controls the player action during deployment phase)
2) DiscoveryController (handle the actions of player during game phase)
3) EndingGameController (output the end game screen)
4) GameController (manage user input and display the current state of the game)
5) GameLogic (main program)
6) GameResources (stores all the resources file)
7) GameState (an enum file consisting of 8 type)
8) HighScoreController (control and display high score)
9) MenuController (handles the ui interaction for main menu,setting menu)
10) UtilityFunctions (contains method for drawing and interaction with the mouse)

## \src\Model
1) AIHardPlayer (contains implementation of hard AI)
2) AIMediumPlayer (contains implementation of medium AI)
3) AIOption (enum of AIOption)
4) AIPlayer (contains implementaion of AI)
5) AttackResult (output result after every shots)
6) BattleShipsGame (control the game flow)
7) Direction (enum of Direction)
8) ISeaGrid (an interface that hold signature to display and allow player to shoot on the grid)
9) Player (contains implementation of player)
10) ResultOfAttack (enum of ResultOfAttack)
11) SeaGrid (is the grid which the ships were deployed)
12) SeaGridAdapter (mask the position of the ship)
13) Ship (contains details about the ship)
14) ShipName (enum of ShipName)
15) Tile (knows its coordinate and state)
16) TileView (enum of TileView)

Fonts folder
1) arial (Arial font)
2) cour (Cour font)
3) ffaccess (ffaccess font)
4) maven_pro_regular (Maven Pro Regular font)

images folder
1) deploy
2) deploy_button_hl
3) deploy_dir_button_horiz
4) deploy_dir_button_vert
5) deploy_play_button
6) deploy_randomize_button
7) discover
8) explosion
9) fdFile
10) fdFolder
11) FileDialog_Active
12) FileDialog_Background
13) FileDialog_Inactive
14) FileDialog_Scroll
15) FileDialog_ScrollSmall

Sounds Files
1) error
2) hit
3) horrordrone
4) lose
5) sink
6) SwinGameStart
