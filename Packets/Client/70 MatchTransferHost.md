| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | SlotId      |

Only the current host can use this packet. The server transfers the host role to the player in the specified slot.   The new host receives [[50 MatchTransferHost]] to notify them of their new role, and [[26 MatchUpdate]] is broadcast to all players.

If the target slot is empty or the slot contains the current host, the server simply re-sends [[50 MatchTransferHost]] to the current host.
