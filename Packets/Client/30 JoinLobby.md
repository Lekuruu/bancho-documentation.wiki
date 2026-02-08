This packet does not contain any data.

Sent when the client enters the multiplayer lobby screen.  
The server:
- Adds the client to the lobby player list
- Sends [[27 MatchNew]] packets for all currently active matches so the client can see available games
- Broadcasts [[34 LobbyJoin]] with the client's user ID to all players currently in the lobby

> [!NOTE]
> Broadcasting the user ID is only required for older clients who had a [lobby player listing](https://github.com/user-attachments/assets/14503c73-2a6c-4633-801d-675dda55d789)