| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | MatchId     |

Used by tournament clients to request information about a specific match. The server validates:
- Client has supporter status
- Client is using a tournament client

If the match exists, responds with [[26 MatchUpdate]] containing the match data (with password hidden). If the match doesn't exist, responds with [[28 MatchDisband]].