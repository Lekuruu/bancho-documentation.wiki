## Joining a Match

When joining the lobby, the server will send all currently available matches to the client, using the [[NewMatch|27-NewMatch]] packet.
It may also update the match, using the [[UpdateMatch|26-UpdateMatch]] packet.

If the player decides to join a match, the client will send a [[JoinMatch|32-JoinMatch]] request packet.
After the server has done the necessary checks, it either refuses the join request, using the [[MatchJoinFail|37-MatchJoinFail]] packet, or the opposite, using the [[MatchJoinSuccess|36-MatchJoinSuccess]] packet.
The server will also put the player inside the `#multiplayer` channel, as well as update the match for all participants, and players inside the lobby.

### Passwords

The client will only ask the player for the password, if the [[NewMatch|27-NewMatch]] or [[UpdateMatch|26-UpdateMatch]] packet have a non-empty password.
As an example, it's enough to just send a space character as the password, to make this happen.

## Creating a Match

If a player decides to create a match, the client will send a [[CreateMatch|31-CreateMatch]] request to the server.
The server then proceeds to do the same stuff, as in the match join packet, i.e. sending a [[MatchJoinFail|37-MatchJoinFail]] packet or [[MatchJoinSuccess|36-MatchJoinSuccess]] packet.

## Leaving a Match

...

## Changing Settings

...

## Starting & Completing a Match

...