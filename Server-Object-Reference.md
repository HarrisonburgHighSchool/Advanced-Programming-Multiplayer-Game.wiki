# Objects

### Player Object

This object represents a player.

**Attributes**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `x`  | `number` | Player's location on the `x` axis |
| `y` | `number` | Player's location on the `y` axis |

# Input from Client

These are the messages that the client will send to the server. The data sent in these packets affects the game state, after which the server updates the clients with relevant changes.

### New Player

The client sends this message when it first connects to the server. Here is the callback function that runs when the server receives a `"new player"` message.

```javascript
socket.on('new player', function() {

    players[socket.id] = new Player(socket.id); // Create a new player object, store it in the players table.

    console.log("New Player: " + socket.id)

});
```

The player object is stored in the `players` table at an index equal to the player object's socket id.


### Movement