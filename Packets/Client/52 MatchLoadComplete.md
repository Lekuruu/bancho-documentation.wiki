This packet does not contain any data.

Sent when the client has finished loading the beatmap and is ready to play. Only processed when the match is in progress. The server marks the player's slot as *loaded*.

Once all playing slots are *loaded*, the server broadcasts [[53 MatchAllPlayersLoaded]] to all players who have the beatmap, signaling that gameplay can begin, and sends [[26 MatchUpdate]].
