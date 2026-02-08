This packet does not contain any data.

Sent when the client leaves a multiplayer match.  
The server:
- Resets the player's slot to *Open* / keeps it *Locked* if it was locked
- Removes the client from the match chat channel with [[66 ChannelRevoked]]
- If the leaving player was the host and was selecting a beatmap, reverts to the previous beatmap
- If players remain and the leaving player was host, transfers host to the next player with [[50 MatchTransferHost]]
    - Broadcasts [[26 MatchUpdate]] to remaining players
- If no players remain and the match isn't persistent, disbands it:
   - Sends [[28 MatchDisband]] to the leaving player and all lobby players
   - Deletes the match from the database if no games were played