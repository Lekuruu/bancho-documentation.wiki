## Joining a Match

When joining the lobby, the server will send all currently available matches to the client, using the [[MatchNew]] packet.
It may also update the match, using the [[MatchUpdate]] packet.

If the player decides to join a match, the client will send a [[JoinMatch]] request packet.
After the server has done the necessary checks, it either refuses the join request, using the [[MatchJoinFail]] packet, or the opposite, using the [[MatchJoinSuccess]] packet.
The server will also put the player inside the `#multiplayer` channel, as well as update the match for all participants, and players inside the lobby.

### Passwords

The client will only ask the player for the password, if the [[MatchNew]] or [[MatchUpdate]] packet have a non-empty password.
As an example, it's enough to just send a space character as the password, to make this happen.

## Creating a Match

...

## Changing Settings

...

## Starting & Completing a Match

...