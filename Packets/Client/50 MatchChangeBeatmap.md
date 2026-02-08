| Size | Datatype  | Description      |
|:----:|:---------:|:-----------------|
|      | [[Match]] | Beatmap Settings |

> [!NOTE]
> This packet is unused in recent versions of osu! in favor of [[41 MatchChangeSettings]]

Only the host can use this packet.  
The server:
- Looks up the beatmap & updates the match's map info
- Sets all ready players back to *NotReady*
- Sends a chat message with the selected beatmap
- Broadcasts [[26 MatchUpdate]] to all players