* Suggested new lessons
	* Player Data
		* gamestate  (transient data - in server variables/RAM)
		```
		//Server Socket 'send-update' message event handler
		socket.on('send-update',function(data){
          if(state.players[socket.id] == null || !socket.auth) return;
          state.players[socket.id].position = data.position; 
          state.players[socket.id].rotation = data.rotation;
          state.players[socket.id].faceIndex = data.faceIndex;
          if(data.lhp){
            state.players[socket.id].lhp = data.lhp;
            state.players[socket.id].lhr = data.lhr;
            state.players[socket.id].rhp = data.rhp;
            state.players[socket.id].rhr = data.rhr;
          }
        });  
		```
		* database (persistent data - in file stored on server)
			* The .env file contains an environment variable used to specify valid userdata keys.
			```
			#Used by the userdata component
			#Example value: "avatar lastScore"
			DATABASE_API_PROPERTIES=
			```
	* Python Data Structures [ref.](https://docs.python.org/3/tutorial/datastructures.html)
	* Stats with consequence
		* Health affecting speed.
		* Player forced to disconnect with custom leave message.

* Better compose and expose VRHUD.


