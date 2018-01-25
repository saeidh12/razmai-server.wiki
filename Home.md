# RazmAI

RazmAI is a strategic game played between artificial intellegents. You have the ability to write your own AIs and have them compete in different maps. The game supports 2 or more players with two or more teams.

## The Game

### Game Structure
Each game is played on a map which is essentially a graph (refered to as the mapgraph). The nodes of the graph are called bases and the edges connections. Every base has its own attack bonus, defense bonus, troop bonus, and a list of connections.

The **Attack bonus** is a positive number. This number gets multiplied by your troops in that base to determine you attack strength.

The **Defense bonus** is also a positive number. This number just like the attack bonus gets multiplied with your troops in the base to determine your defense strength.

The **Troop bonus** is a positive integer. This number gets added to your bases troop count at the beginning of every turn.

Each player has a set of bases defined in the the gamemap which they controll its troops. The bases that are not for any of the players (nutral bases) can also be defined in the map and can also have troops in them. The nutral bases are exatly like other bases and function the same with the key deffrence that since they don't have a player, they can not attack anywhere.

### Game Play
Once a player's turn has arrived, their bases get their troop bonuses, and their AI is called and passed the gamemap, player list, team list, and the player themself's details. 

In the gamemap, the player can only see an indicator for their enemy teams' troop count in their bases (indicated by 1 as weak, 2 as medium strength, and 3 as strong). 

The AI then has to generate a move to be made by each base. Each base only gets to make one move. The moves consist of a from base (which must be owned by the player), a to base (which must be connected to the from base), number of troops envolved in the move, and a move type. The move types are; attack, support, send. 

**Attack** basically sends the troops to the destination base with the goal to overcome it's troops. If successful, the base will be owned by the attacker. If the attacker's attack strength and the defender's defense strength cancel each other out, the base becomes nutral. On the event that the attacker is victorious, the number of the map's conquer bonus will be added to the player's ne base.

**Support** will send the troops to be added to the destinations troop count.

**Send** will support if the destination is an ally and attack otherwise.
If there are more than one move for a base, only the first is done.

### Game Objective
The goal of the game is to completely conquer all of your opposing teams' bases. Then the game will end and the only team on the map will be victorious.
