| Size |   Datatype    |    Description    |
|:----:|:-------------:|:------------------|
|      | [[MatchJoin]] | MatchJoin Request |

The [[MatchJoin]] struct contains the match ID and password.  
The server validates:
- The match exists (otherwise sends [[28 MatchDisband]] and [[37 MatchJoinFail]])
- The client isn't banned from the match
- The password is correct, if set
- There's an available slot

On success, the server:
- Assigns the client to the first available slot
- Sends [[36 MatchJoinSuccess]] with the match data
- Adds the client to the match's chat channel
- Broadcasts [[26 MatchUpdate]] to all players in the match

On failure, responds with [[37 MatchJoinFail]].