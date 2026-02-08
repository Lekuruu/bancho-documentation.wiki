This packet does not contain any data.

Sent when the client finishes playing the map.  
The server:
- Updates the player's slot status to *Complete*
- Broadcasts [[26 MatchUpdate]] to sync the slot status
- When all slots have completed the map, calls the match finish routine which:
    - Broadcasts [[58 MatchComplete]] to all players
    - Resets slot statuses and unreadies players

> [!NOTE]
> It is advised to add a safety-timeout, once the first finish packet reaches the server. There have been cases where the match would deadlock due to a client not sending a finish packet for some reason.
