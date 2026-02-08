This packet does not contain any data.

Sent when the client leaves the multiplayer lobby screen.
The server:  
- Removes the client from the lobby player list 
- Broadcasts [[35 LobbyPart]] with the client's user ID to all other players currently viewing the lobby

> [!NOTE]
> Broadcasting the user ID is only required for older clients who had a [lobby player listing](https://github.com/user-attachments/assets/14503c73-2a6c-4633-801d-675dda55d789)