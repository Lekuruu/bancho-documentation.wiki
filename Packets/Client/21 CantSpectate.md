Sent when the client doesn't have the beatmap that the spectated player is playing.

This packet does not contain any data.

The server proceeds to broadcast [[22 SpectatorCantSpectate]] with the client's user ID to both the spectated player and all other spectators, so they know this spectator cannot view the gameplay.