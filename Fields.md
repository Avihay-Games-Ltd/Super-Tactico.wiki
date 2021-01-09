## GameManager

**public enum Type**- Sea,Land,Both.<br />
Every tool and tile in the game will get his type.<br />
The Type of a tool will decide on what kinds of tiles this tool can step,<br />
and the type of a tile will be for checking if a tool can step on it.<br />

**public enum Direction**-Left,Right,Up,Down.<br />
This enum represents the possible movement directions.<br />
If one of the players want to move a tool, after he click on the wanted tile the direction will pass to the <br />
ToolMovement of the tool and it will execute the movement.<br />

   **int TurnPlayerID**- <br />
     Stores the ID of the player whose turn is the current turn.<br />
     With this variable every turn the GameMnager knows which player can move his tool.<br />

   **bool GameOver**- <br />
     A boolean that intiliazed to be false, and after every turn checked to become true if one of the players won(or it's a tie);
     When this variable's value become true, the game is over<br />
 (with message on the screen that declares about a winner) and returns to the main menu.<br />
   

 **Tile ClickedTile**- <br />
A reference to the tile that the current turn player clicked on to move the tool that steps on.<br />
It used when the player regrets and click on another tile, so all the previous clicked tile return to normal.<br />
(by using this reference to get to the tile)<br />
 **GameObject Board**- <br />
 A reference to the game's board.<br />
By the board, the GameManager knows the structure of the board and to which tiles can be reached from a specific tile.<br />

 **public List<GameTool> Player1Tools** && **public List<GameTool> Player2Tools** <br />

lists of the game tools of each player.<br />
With this list, the GameManager knows how many tools left for the player.<br />
For example, if one of the lists is empty, the game is over and the other player wins.<br />



## Board

**Dictionary<Tile, Dictionary<Direction , Tile>> board**- <br />
The board of the game is logically organized in the Dictionary data structure.<br />
A Dictionary has keys and value - each unique key has a value.<br />
In this the Dictionary, the keys are the tiles in the board and the value is also <br />
a Dictionary with Directions as keys and Tiles as value.<br />
Each tile you gives as a key to the board gives you a  Dictionary that shows which tile is found in<br />
all the every direction from the tile.<br />

## Tile

**int rownum**- <br />
The row num of the tile.can be between 1-20.<br />
This variable helps to locate the tile if needed.<br />
<br />
**int tilenum**- <br />
The tile num in the row. can be between 1-20.<br />
This variable helps to locate the tile if needed.<br />
<br />
**string fieldType**- <br />
Stores a string that represent the name of the field in the game.<br />
For example : "Neutral sea","Player1 island","Player2 land " etc.<br />
This field is needed because it helps to check if one of the players' flag is on the other's island.<br />
Another way that it helps to know where to initialize the set of tools of each player.<br />
<br />
**[SerializeField]GameTool.Type type**- <br />
This field represents the type of the tile: Sea or Land.<br />
By this type, we know which tool can step on this tile, and when to make it available to move to.<br />
This field is SerializeField, such that game designers can change the tiles as they think.<br />
<br />
**GameTool currentStepingGameTool**- <br />
Reference to the current GameTool that steps on the tile.<br />
The uses of this refernce are very important:<br />
* To know every tool's location in the game.<br />
* If the player move with one of it's tools to another tile - to know if there is an opponent's tool there and there is a battle or not.<br />
**GameManager game**- <br />
Refernce to the GameManager.<br />
This refernce goal, is to update the clickedTile if the current tile has been clicked,<br />
and to activate some GameManager's relevent functions that depends on tile's click.<br />

**Material regMaterial**- <br />
The regular material of the tile:<br />
Sea Material for Sea tiles and Land Material for Land tiles.<br />

**Material transparent1**- <br />
When the tiles becomes available to move to,<br />
the tile will gain a transparent coating to notice the player which tiles the tool he chose can walk to.<br />

**Material transparent2**- <br />
If the players stand with the mouse on an available tile,<br />
it will get another transparent coating to notice the player that if he mouseclick there,<br />
 the tool wil move to thi tile.<br />

**bool canBeClicked**- <br />
A boolean variable that becomes true if it has tool of the player whose turn is the current turn.<br />
<br />
**bool canWalkTo**- <br />
A boolean variable that becomes true if a clicked tool can walk to this tile.<br />
<br />
**bool gameToolResized**- <br />
When the player mouse over on is turn above tile with one of his tools, the tool's size grows by 0.1 scale,<br />
to notice the player which tool he picks if he mouse click there<br />
This boolean variable makes sure that the tool wont resize more then 0.1 scale.<br />

## Tools

### GameTool


**int PlayerID**-<br />
 stores the ID(1 or 2) of the player that this tool belongs to.<br />
This is a very important field because according to it the movement ability of the tool be activate or deactivate.<br />

**[SerializeField] int rank**-<br />
 stores the rank (strength) of the tool.<br />
The rank will be the factor that decides which tool is the winner during battle:<be />
If one tool has a higher rank then the other it wins in battle and the other tool will be destroyed.<br />
If two tools have the same rank both of them will be destroyed in battle.<br />
The ranks are numbers in the range 1-8( 1 is the weakest and 8 the strongest).<br />
The field is serialized, with the purpose to give game designers the opportunity to change the strength of the tools as they want.<br />

**[SerializeField] Type type**-<br />
 stores the Type(enum from The GameManager) of the tool.<br />
The Type of tool can be Land, Sea, or Both.<br />
It decides on which tiles the tool can move and which tool he can attack or be attacked by.<br />
The field is serialized, with the purpose to give game designers the opportunity to change the type of the tools as they want.<br />


**bool ranked**-<br />
Stores true if a tool already got his rank.<br />
It's important because .<br />


### ToolMovment

 **Animator anim**-<br />
The Animator of the tool.<br />
When a tool is standing, moving, attacking, been destroying, the animator turns on the right animation.<br />
In this specific reference of the Animator, the purpose is to turn on the moving animation when the tool is moving.<br />
 **Direction prevoius**-<br />
Stores the previous moving direction.<br />
It's needed for knowing to which direction to rotate the tool before moving.<br />
 **Direction current**-<br />
Stores the  current moving direction.<br />
It's needed for knowing to which direction to rotate the tool before moving.<br />
 **readonly static  float tileSize**-<br />
Stores the size of the tiles in the game (5f X 5f).<br />
It's needed to know how far the tool needs to go while moving between tiles.<br />
 **Vector3 PosToWalk**-<br />
Stores the position of the tile that the tool moves to.<br />
while the tool is not moving, PosToWalk equals to the current position of the tool.<br />
 **[SerializeField]  int tilesToPass**-<br />

### Loading

**[SerializeField]int loadCapability**-<br />
This variable represent the number of tools that the tool can load.<br />
This variable gets initialize in the start of the game when the tools is created.<br />
This is a SerializeField because maybie game designers will want to change the load capabilities of the tools<br />
if they think it's better<br />
<br />
**[SerializeField] bool canBeLoaded**-<br />
A boolean variable that stores if the tool i loadable or not.<br />
This field is a SerializeField 'because maybie game designers will think the some tools need to be unloadable,
or maybie they will want to cancel all the loading ability and they will set all the tiles load ability to **false**.<br />
<br />
**bool setCapability**-<br />
A boolean variable the makes sure that after the initialize of the loading capability of a tool it's unchangeable.<br />
<br />
**List<GameTool> loadedGameTools**-<br />
List of all the tools are loaded on this tool.<br />
This list's size cannot be greater then the loadCapability of the tool.<br />

