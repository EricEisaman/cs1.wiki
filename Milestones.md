* Migrate to lowdb.
  * Send the player's public data to all clients when sending new player data.
  * When sending players already here, send all players' public data from database as well.

* On client side socket disconnect, restart game.

* Implement array of coordinates for spawn points in client-config.js