## Constant GameObjets
###  GameManager

The GameManager gather inside it all the processes of the game's conduct.<br />
It include all the data about the game in every single moment,and almost all the other Gameobjects has a reference to it.<br />


### Board 

The Board object is actually the game's world in Super tactico.<br />
It is crearted a the bdginning of the game and stays until the game is over<br />
The Board is 20 X 20 tiles ,and each tile is 5 X 5 meters(int unity the axises reoresent by meters).

### Tile
The Tile is a GameObject that can contain a tool that steps on it.<br />
Tiles will be created with the board  in the start of the game and will be destroyed in the end.<br />

### Camera

The Camera in the game is the main camera.<br />
Genrally the camera focus on the the screen in a stright view, 
but during the game the players can rotate it as they want in order to get a better view on thheir tools and movment options.



## Prefabs

### Tools
The tools in the game are the core of the game.<br />
by move the tools, the players express their strategies and try to bring thmeselves closer to winning the game.<br />
The tools will be created in the start of the game's scene on a random tile on the player's part of the board,<br />
and will be destroyed in two ways:<br />
* Killed by another tool.
* The game is over and returns to the Main Menu.

(Images of the tools can be found at the README.md)

<br />
The tools in the game divides to three groups:<br />
    
* Soldiers:<br />

The land soldiers divided to 6 armies from WW1:<br />
German Army , AusrtoHungarian Army , Russian Army , French Army , USA Army and British Army.<br />
The player can choose three combinations of those army to play:<br />
GermanY & AusrtoHungaria , France & Russia , USA & Britian<br />
Each player gets 8 kind of soldiers - five soldeirs from the first army and a "reinforcment" of three soldiers from the second army.

* Planes:<br />

There are two kinds of planes in  the game:<br />
Fighter Aircraft and Reconnaissance Plane.<br />
The planes can load 5 and 2 soldiers, respectivly.In one hand, planes can transport them more then one tile in a turn when they loaded, :<br />
and its very important for planning strategies, but in the other hand thy cant load on thmeselves the opponent's flag , so the player cant depend only on the planes abilities to win.

* Ships:<br />

There are four kinds of ships in  the game:<br />
M7 ship , M4 Ship , Reconnaissance Boat and Rescue Boat.<br />
Each ship can load on it soldiers , some can load other boats too, and the M7 Ship can also load Reconnaissance Plane.<br />
