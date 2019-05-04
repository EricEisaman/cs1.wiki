* Player data is sent over the network only when a change occurs.  Such changes include:
	* position
	* rotation
	* avatar
	* message (Still to be implemented in current version.)
* An individual grabbable body's data is sent over the network when:
	* The body is in a **moving** state when update is called.
	* An event or socket message may be emitted or state change made due to a game state trigger.
		* For example: play or stop an associated 3D sound when a player is within a threshold of a body.
* Data may be sent over the network for a user created sound effect, not associated with a body when:
	* A game state trigger fires a socket message.
		