Notifies all players that a specific player has requested to skip the intro.

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | SlotId       |

This packet is broadcast to all players in the match when an individual player sent a [[skip request|60 MatchSkip]]. The client uses this to show which players have voted to skip.
