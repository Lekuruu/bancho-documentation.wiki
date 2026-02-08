| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | SlotId      |

Only the host can use this packet. The server toggles the slot's lock status:
- If the slot is *Open*, it becomes *Locked*
- If the slot is *Locked*, it becomes *Open*
- If the slot has a player (and it's not the host), that player is kicked from the match

Broadcasts [[26 MatchUpdate]] after the change.