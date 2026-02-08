| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | SlotId      |

The client requests to move to a different slot in the match.  
The server validates that the target slot is open, then moves the player's slot data to the new position and resets the old slot. Broadcasts [[26 MatchUpdate]] to all players.