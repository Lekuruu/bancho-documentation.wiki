This packet will ask the server to change the client's status.

| Size |     Datatype     | Description  |
|:----:|:----------------:|:------------:|
|      | [[StatusUpdate]] | StatusUpdate |

When the server receives this packet, it updates the client's status (action, beatmap, mods, mode, ...). If the game mode changed, the server reloads the player's stats for that mode.  
The server then distributes the updated stats to:
- The client itself
- All current spectators
- Other clients that don't request stats automatically

> [!NOTE]
> From ~2008-2011, the status of every player was automatically sent to each client by the server.
> Nowadays, clients use a polling-based approach, where information is requested when necessary.
> Read more at [[Players]].
