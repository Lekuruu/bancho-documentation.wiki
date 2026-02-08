| Size | Datatype  | Description    |
|:----:|:---------:|:---------------|
|      | [[Match]] | Match Settings |

The client requests to create a new multiplayer match. The server validates the request (client must be in lobby, not silenced, not already in a match) and creates the match.

On success, the server:
- Creates a match chat channel (`#multi_<id>`)
- Automatically assigns the host to slot 0
- Responds with [[36 MatchJoinSuccess]]
- Broadcasts [[27 MatchNew]] to all players in the lobby

On failure, the server responds with [[37 MatchJoinFail]].