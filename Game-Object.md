## Game
The game object is essentially the object that represents the game. It's properties are:

**Turns:[]gamemap.MapGraph** This as the name suggests is a list of mapgraphs each being a turn in the game and the last one being the most recent turn.

**Players:[]Player** This is a list of the players which are playing the game.

**Teams:[][]int** This is a two dimension array representing the teams. Each row corresponds to a team in the game. Each team member is represented by their index in the Player list.

**Time_limit:float64** (not supported yet)


## MapGraph
The map is the object that holds the specifications of the playing ground including:

**Number_of_players:int**  This property tells you the number of players the map supports.

**Weak_delimiter:int**  This property is the delimiter which defines if the troop count in a base is considered weak (for use in presenting enemy troops to a player).

**Medium_delimiter:int**  This property is the delimiter which defines if the troop count in a base is considered medium or strong (for use in presenting enemy troops to a player).

**Conquer_bonus:int**  This is the number of troops added to the base of a player when it conquers another base.

**Bases:[]Base**  This is the representaion of the graph of the game which is a list of bases.


## Player
Each player has these properties:

**Name:string** The name of the player.

**Team_index:int** The index of their team in the team list in the game object.

**Player_index:int** The index of the player itself in the player list in the game object.

**Code_name:string** The name of their AI code in the AIs folder. The code that will be run to generate their moves.


## Base
The bases in the map represent a node in the mapgrapgh and their connections the edges. (The graph is a directed graph)

**Occupying_player:int** This is the index of the player (in the game's player list) occupying the base.  -1 means the base is nutral.

**Troop_coun:int** The troops count of the base.

**Attack_bonus:float64** The number that will be multiplied with the troop count to define the attack strength of the base.

**Defense_bonus:float64** The number that will be multiplied with the troop count to define the defense strength of the base.

**Troop_bonus:int** The number of troops that will be added to this base at the beginning of each turn if the base is occupied by a player.

**Connections:[]int** The list of the index of other bases this base is connected to.

**X:int** This is the x-coordinate of the base for use in guis.

**Y:int** This is the y-coordinate of the base for use in guis.
