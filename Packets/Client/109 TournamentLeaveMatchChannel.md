| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | MatchId     |

Used by tournament clients to leave a multiplayer match's chat channel. The server validates:
- Client has supporter status
- Client is using a tournament client
- The match exists

On success, the client is removed from the match's chat channel and receives [[66 ChannelRevoked]].
