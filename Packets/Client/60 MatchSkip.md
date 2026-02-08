This packet does not contain any data.

Sent when the client requests to skip the intro of a beatmap during a multiplayer match. Only processed when the match is in progress.  
The server:
- Marks the player's slot as skipped
- Broadcasts [[81 MatchPlayerSkipped]] with the slot ID to all players in the match
- Once all playing slots have skipped, broadcasts [[61 MatchSkip]] to all players to trigger the actual skip
