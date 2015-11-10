# Networking

A server exists somewhere for players to connect to. The limit of players per server is two, since this game is a two-player networked game. When the player chooses to play multiplayer, the player connects to the IP address that the player specifies. The server will then send a "Connect" message to any other clients.

There is actually a separate timer running on the client to send data to the server. Here are a list of "commands" that it sends:

Level [x]
* Tells the client which level the player(s) already connected are on.

Collect [x][y]
* Tells the client that another player has collected a collectible at the position (x, y).

Finished
* Tells the client that another player has finished the level.

Reset
* Tells the client that another player has reset the level, whether by pressing "r" or by dying.

Remove [x][y]
* Tells the client that the block at the position (x, y) has been removed.

Block[x][y]
* Tells the client that a block has been placed at the position (x, y)

[x][y][d]
* Gives the client the updated x position, y position, and direction the other player is facing.