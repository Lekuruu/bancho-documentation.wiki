| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | MatchId     |

Used by tournament clients to join a multiplayer match's chat channel without actually joining the match. The server validates:
- Client has supporter status
- Client is using a tournament client
- The match exists

On success, the client is added to the match's chat channel and receives [[67 ChannelAvailableAutojoin]] for the channel.
