# Data Flow
___

* Player data is sent over the network only when a change occurs.  Such changes include:
	* position
	* rotation
	* avatar
	* message
* An individual body's data is sent over the network when:
	* The body is in a **moving** state when update is called.
	* A **change** is emitted due to a game state trigger.
		* For example: play or stop an associated 3D sound when a player is within a threshold of a body.
* Data is sent over the network for a user created sound effect, not associated with a body when:
	* A **change** is emitted due to a game state trigger.
		* For example: play or stop sound when 3 bodies are within a specified distance of each other.
