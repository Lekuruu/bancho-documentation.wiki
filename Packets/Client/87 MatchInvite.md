| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | UserId      |

Invites the specified player to the client's current multiplayer match.  
The server validates:
- Client is not silenced
- Client is in a match
- Target exists and is online
- Target is not an IRC or tournament client
- Target is not already in the same match
- Rate limiting to prevent spam

On success, the target receives [[88 Invite]] with a message containing the match invite link.