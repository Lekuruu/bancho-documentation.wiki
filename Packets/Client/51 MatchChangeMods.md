| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   | [[Mods]] | Mods        |

The behavior depends on whether freemod is enabled:

**Without freemod:**  
Only the host can change mods. The server updates the match-wide mods and unreadies all players if mods changed.

**With freemod:**  
Any player can change their own mods. The host can only change speed-relevant mods (DT, HT, NC) which apply to everyone. Other players can change mods allowed in freemod.

Broadcasts [[26 MatchUpdate]] after the change.