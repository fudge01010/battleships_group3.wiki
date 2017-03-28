There are detailed notes within each code file. Each file has a summary at the beginning of the code explaining what the class function is. There are also notes at the beginning of each method providing a description of its function and also some descriptions of specific commands. 

Below is a list all of the code files and some examples of the useful notes in them.

**DeploymentController.vb:**    

    `''' <summary>    
     ''' The DeploymentController controls the players actions
     ''' during the deployment phase.
     ''' </summary>`

    `''' <summary>`
     `''' Handles user input for the Deployment phase of the game.`
     `''' </summary>`
     `''' <remarks>`
     `''' Involves selecting the ships, deloying ships, changing the direction`
     `''' of the ships to add, randomising deployment, end then ending`
     `''' deployment`
     `''' </remarks>`

**DiscoveryController.vb:**  

    `''' <summary>`
    `''' The battle phase is handled by the DiscoveryController.`
    `''' </summary>`

    `''' <summary>`
    `''' Attack the location that the mouse if over.`
    `''' </summary>`
    `Private Sub DoAttack()`

**EndingGameController.vb:**  

    `''' <summary>
    ''' The EndingGameController is responsible for managing the interactions at the end
    ''' of a game.
    ''' </summary>`

    `''' <summary>
    ''' Draw the end of the game screen, shows the win/lose state
    ''' </summary>
    Public Sub DrawEndOfGame()`

**GameController.vb:**  

    `''' <summary>
    ''' The GameController is responsible for controlling the game,
    ''' managing user input, and displaying the current state of the
    ''' game.
    ''' </summary>
    Public Module GameController`

    `''' <summary>
    ''' Starts a new game.
    ''' </summary>
    ''' <remarks>
    ''' Creates an AI player based upon the _aiSetting.
    ''' </remarks>
    Public Sub StartGame()`

**GameLogic.vb:**

    `'Opens a new Graphics Window
     SwinGame.OpenGraphicsWindow("Battle Ships", 800, 600)`

**GameResources.vb:**

    `''' <summary>
    ''' The Resources Class stores all of the Games Media Resources, such as Images, Fonts
    ''' Sounds, Music.
    ''' </summary>`

**GameState.vb:**

    `''' <summary>
     ''' The GameStates represent the state of the Battleships game play.
     ''' This is used to control the actions and view displayed to
     ''' the player.
     ''' </summary>`

    `Public Enum GameState
         ''' <summary>
         ''' The player is viewing the main menu.
         ''' </summary>
         ViewingMainMenu`

**HighScoreController.vb:**

    `''' <summary>
     ''' Controls displaying and collecting high score data.
     ''' </summary>
     ''' <remarks>
     ''' Data is saved to a file.
     ''' </remarks>`

    `''' <summary>
    ''' Handles the user input during the top score screen.
    ''' </summary>
    ''' <remarks></remarks>
    Public Sub HandleHighScoreInput()
        If SwinGame.MouseClicked(MouseButton.LeftButton) OrElse SwinGame.KeyTyped(KeyCode.VK_ESCAPE) OrElse SwinGame.KeyTyped(KeyCode.VK_RETURN) Then
            EndCurrentState()
        End If
    End Sub`

**MenuController.vb:**

    `''' <summary>
     ''' The menu controller handles the drawing and user interactions
     ''' from the menus in the game. These include the main menu, game
     ''' menu and the settings m,enu.
     ''' </summary>`

    `''' <summary>
    ''' The menu structure for the game.
    ''' </summary>
    ''' <remarks>
    ''' These are the text captions for the menu items.
    ''' </remarks>
    Private ReadOnly _menuStructure As String()() = { _
                New String() {"PLAY", "SETUP", "SCORES", "QUIT"}, _
                New String() {"RETURN", "SURRENDER", "QUIT"}, _
                New String() {"EASY", "MEDIUM", "HARD"}}`

**UtilityFunctions.vb:**

    `''' <summary>
     ''' This includes a number of utility methods for
     ''' drawing and interacting with the Mouse.
     ''' </summary>`

    `''' <summary>
    ''' Draws a large field using the grid and the indicated player's ships.
    ''' </summary>
    ''' <param name="grid">the grid to draw</param>
    ''' <param name="thePlayer">the players ships to show</param>
    ''' <param name="showShips">indicates if the ships should be shown</param>
    Public Sub DrawField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal showShips As Boolean)
        DrawCustomField(grid, thePlayer, False, showShips, FIELD_LEFT, FIELD_TOP, FIELD_WIDTH, FIELD_HEIGHT, CELL_WIDTH, CELL_HEIGHT, CELL_GAP)
    End Sub`

**AIHardPlayer.vb:**

    `''' <summary>
        ''' If source shot and shootat shot are on the same row then 
        ''' give a boolean true
        ''' </summary>
        Public ReadOnly Property SameRow() As Boolean
            Get
                Return _ShotAt.Row = _Source.Row
            End Get
        End Property`

**AIMediumPlayer.vb:**

    `Public Class AIMediumPlayer : Inherits AIPlayer
    ''' <summary>
    ''' Private enumarator for AI states. currently there are two states,
    ''' the AI can be searching for a ship, or if it has found a ship it will
    ''' target the same ship
    ''' </summary>
    Private Enum AIStates
        Searching
        TargetingShip
    End Enum`

**Ship.vb:**

    `''' <summary>
    ''' The type of ship
    ''' </summary>
    ''' <value>The type of ship</value>
    ''' <returns>The type of ship</returns>
    Public ReadOnly Property Name() As String`

**TileView.vb:**

    `Public Enum TileView
    ''' <summary>
    ''' The viewer can see sea
    ''' </summary>
    ''' <remarks>
    ''' May be masking a ship if viewed via a sea adapter
    ''' </remarks>
    Sea`

**Tile.vb:**

    `''' <summary>
    ''' Has the tile been shot?
    ''' </summary>
    ''' <value>indicate if the tile has been shot</value>
    ''' <returns>true if the tile was shot</returns>
    Public Property Shot() As Boolean`

**AIOption.vb:**

    `Public Enum AIOption
    ''' <summary>
    ''' Easy, total random shooting
    ''' </summary>
    Easy`

**AIPlayer.vb:**

    `''' <summary>
        ''' The row of the shot
        ''' </summary>
        ''' <value>The row of the shot</value>
        ''' <returns>The row of the shot</returns>
        Public Property Row() As Integer`

**AttackResult.vb:**

    `''' <summary>
    ''' The result of the attack
    ''' </summary>
    ''' <value>The result of the attack</value>
    ''' <returns>The result of the attack</returns>
    Public ReadOnly Property Value() As ResultOfAttack`

**BattleShipsGame.vb:**

    `''' <summary>
    ''' The AttackCompleted event is raised when an attack has completed.
    ''' </summary>
    ''' <remarks>
    ''' This is used by the UI to play sound effects etc.
    ''' </remarks>
    Public Event AttackCompleted As AttackCompletedHandler`

**Direction.vb:**

    `Public Enum Direction
    ''' <summary>
    ''' The ship is oriented left/right
    ''' </summary>
    LeftRight`

**ISeaGrid.vb:**

    `'' <summary>
    ''' Indicates that the grid has changed.
    ''' </summary>
    Event Changed As EventHandler`

**Player.vb:**

    `''' <summary>
    ''' Returns the game that the player is part of.
    ''' </summary>
    ''' <value>The game</value>
    ''' <returns>The game that the player is playing</returns>
    Public Property Game() As BattleShipsGame`

**ResultOfAttack.vb:**

    `Public Enum ResultOfAttack
    ''' <summary>
    ''' The player hit something
    ''' </summary>
    Hit`

**SeaGrid.vb:**

    `''' <summary>
    ''' The height of the sea grid
    ''' </summary>
    ''' <value>The height of the sea grid</value>
    ''' <returns>The height of the sea grid</returns>
    Public ReadOnly Property Height() As Integer Implements ISeaGrid.Height`

**SeaGridAdapter.vb:**

    `''' <summary>
    ''' Create the SeaGridAdapter, with the grid, and it will allow it to be changed
    ''' </summary>
    ''' <param name="grid">the grid that needs to be adapted</param>
    Public Sub New(ByVal grid As SeaGrid)`
