This packet does not contain any data.

Sent when the client does not have the selected beatmap in the multiplayer match. If no beatmap has been selected yet (beatmap_id is 0 or -1, meaning the host is choosing), this packet is ignored.

Otherwise, the server updates the player's slot status to *NoMap* and broadcasts [[26 MatchUpdate]].
