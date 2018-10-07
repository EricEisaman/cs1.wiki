
Many game state properties do not change at regular frequent intervals.  Examples of such properties include: non-3d sound states, and player stats.

Game state trigger objects are sent over the socket via the **trigger** channel.  Here are some example trigger objects:

```
{
 type: 'sound',
 name: 'yay',
 state: 'off'
}
```
```
{
 type: 'stat',
 playerName: 'Alicia',
 statName: 'score',
 value: 100
}
```