The client wants to stop spectating. (Read more at [[Spectating]])  
This packet does not contain any data.

The server performs the following operations:
- Removes the client from the target's spectator list
- Removes the client from the `#spectator` channel and sends [[66 ChannelRevoked]]
- Sends [[14 SpectatorLeft]] to the target with the client's user ID
- Sends [[43 FellowSpectatorLeft]] to all remaining spectators
