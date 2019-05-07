The **gameStart** event has been implemented in the following fashion: 

```
// Create a new event    
    let event = new CustomEvent(
      "gameStart", 
      {
        detail: {
          message: "Let's play!",
          time: new Date(),
        },
        bubbles: true,
        cancelable: true
      }
    );

    // Dispatch the event
    document.body.dispatchEvent(event);

```