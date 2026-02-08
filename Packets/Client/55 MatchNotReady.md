This packet does not contain any data.

Sent when the client reverts their ready status in a multiplayer match. The server updates the player's slot status to *NotReady* and broadcasts [[26 MatchUpdate]].

> [!NOTE]
> This packet actually shares the same handler as [[59 MatchHasBeatmap]]
> Both set the slot status to *NotReady*.
