# Game State Trigger API
___

Many game state properties do not change at regular frequent intervals.  Examples of such properties include: 3d sound states, non-3d sound states, and player scores/stats.

Game state trigger objects are sent over the socket via the **trigger** channel.  The format of the trigger objects are as follows:

```
{
 type: 'sound'
}
```