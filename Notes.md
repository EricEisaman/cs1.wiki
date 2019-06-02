## Socket Addons

We need to decide upon a baseline socket messaging API contained within the main client and main server sockets.  Any additional messaging and associated functionality should be brought in via **addons**.

## State Tracking

Consider the A-Frame state component to store game state on client.  Also, check device characteristics early on and store in CS1 global object. 

On server side the **main-socket.js** holds a state object which is passed to socket addons requiring it. 

## Player and Collectible Component 

Separate the detecting of an avatar upgrade collectible from the setting of the player avatar.  Conduct the setting of the player avatar through the **player component**.



## IoT API

I plan to add a Foreign Function Interface (FFI) for more robust implementations.


## Cache Strategies

* cache first then fallback to the network (**To be set as DEFAULT**)
* offer more cache strategies and explanations

## lessons

New lesson ideas:
* dependency injection
* closures
* scope
* events
* listeners
* hooks

## ufo component

The current ufo component, used in the CS1 Game Engine demo, simply broadcasts the ufo target to all players.  This avoids sending ufo position and rotation data continuously across the network and enables ufo motion to be carried out smoothly on each client.  This does however present the drawback that the ufo will currently always start at the same point which means it may already be above a target yet on a recently logged in player it will take some time to get to the target.  **I could do a one time network request to get the position of the ufo if it has a target.**

Another related issue is that currently all players send their current position and rotations across the network.  I may want to pause this behavior for players caught in the ufo tractor beam because this behavior can be carried out on each client smoothly without the need for continuous updates across the network. **This can be handled with a network wide caught event.**

Another aspect related to the ufo component which needs improvement is the quality of movement. The current ufo moves at a constant speed. I intend to change this to have the ufo accelerate to some max speed and begin reverse thruster deceleration once within a threshold of the target.  In addition, I plan to add 3 levitation engines on the bottom of the current ship model. This change though will not have any bearing on the ufo component.