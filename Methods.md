## GameManager

 **void ToolsInit()**<br />
   This function initializes the sets of the tool for both players.<br />
   At the beginning of the game, this function automatically called.<br />
   After the game begins, the players can randomize
 **int GetTurnPlayerID()**<br />
 
**void SetTurnDetails()**<br />
    
 **void PassTurn()**<br />

**void SetClickedTile(Tile clickedTile)**<br />
**void ResetClickedTile()**<br />

**void ActivateTileMovementOptions()**<br />
**void DeactivateTileMovementOptions()**<br />
**void Battle(GameTool tool1,GameTool tool2)**<br />

## Board

**Dictionary<Tile, Dictionary<ToolMovement.Direction, Tile>> GetBoard()**<br />
**void Setup()**<br />
**void Print()**<br />
## Tile

**void setCanBeClicked(bool canBeClicked)**<br />
**void SetCurrentStepingGameTool(GameTool currentStepingGameTool)**<br />
**GameTool GetCurrentStepingGameTool()**<br />
**void OnMouseDown()**<br />
**void OnMouseOver()**<br />
**void OnMouseExit()**<br />
**void SetCanWalkTo()**<br />
**void UnSetCanWalkTo()**<br />
**bool GetCanWalkTo()**<br />
**int GetTileNum()**<br />
**int GetRowNum()**<br />
**string GetFieldType()**<br />
**Type GetType()**<br />
**void TileSetup()**<br />

## Tools


### GameTool

**int GetToolsPlayerId()**<br />
   
**Type GetTileType()**<br />

**void Typing()**<br />
    
      
     
**void Ranking()**<br />


### ToolMovment
**void Movement()**<br />
**void TurnLeft()**<br />
**void TurnRight()**<br />
**void TurnUp()**<br />
**void TurnDown()**<br />
**void MoveTo(Direction direction)**<br />

### Loading

**void Load(GameTool gameTool)**<br />
    
**bool OnLoad(string gameToolName)**<br />
**bool CanBeLoaded(GameTool gameTool)**<br />
**void setCapability()**<br />