# Networking
Each player has an id number, which is used to track which player is which when sending and receiving packets.

When the player chooses to play multiplayer, a server on his computer is created, and he is connected to this server. For another player to connect, he must enter the IP address of the server, which will connect him. Once players are connected, the position info of each player will be sent to the server every time the update() function is called.

If you wanted to send a packet, it would look like this: [id] [x] [y]. Here is an example of what the packets would look like if the player's id was 2 and the position was (20, 30):

- 2 20 30