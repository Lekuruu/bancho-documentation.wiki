| Size | Datatype  | Description    |
|:----:|:---------:|:---------------|
|      | [[Match]] | Match Settings |

Only the host can use this packet.  
The server updates the match settings based on the provided match data and broadcasts [[26 MatchUpdate]] to all players in the match.

If the host updates the beatmap of the match, the server:
- Looks up the beatmap & updates the match's map info
- Sets all ready players back to *NotReady*
- Sends a chat message with the selected beatmap
- Broadcasts [[26 MatchUpdate]] to all players