## Joining a Match

When joining the lobby, the server will send all currently available matches to the client, using the [[NewMatch|27-NewMatch]] packet.
It may also update the match, using the [[UpdateMatch|26-MatchUpdate]] packet.

If the player decides to join a match, the client will send a [[JoinMatch|32-JoinMatch]] request packet.
After the server has done the necessary checks, it either refuses the join request, using the [[MatchJoinFail|37-MatchJoinFail]] packet, or the opposite, using the [[MatchJoinSuccess|36-MatchJoinSuccess]] packet.
The server will also put the player inside the `#multiplayer` channel, as well as update the match for all participants, and players inside the lobby.

### Passwords

The client will only ask the player for the password, if the [[NewMatch|27-NewMatch]] or [[UpdateMatch|26-MatchUpdate]] packet have a non-empty password.
As an example, it's enough to just send a space character as the password, to make this happen.

## Creating a Match

If a player decides to create a match, the client will send a [[CreateMatch|31-CreateMatch]] request to the server.
The server then proceeds to do the same stuff, as in the match join packet, i.e. sending a [[MatchJoinFail|37-MatchJoinFail]] packet or [[MatchJoinSuccess|36-MatchJoinSuccess]] packet.

## Leaving a Match

When a player leaves the match, the client sends a [[LeaveMatch|33-LeaveMatch]] packet to the server, which then proceeds to remove them from the `#multiplayer` channel, empty their slot and update the match to all other players, as well as all players inside the lobby. If the match ends up being empty, it will be disbanded by the server, using the [[DisbandMatch|28-DisbandMatch]] packet.

## Changing Settings

### General Settings

There are many packets to change the current state of the match, however most of the settings will get updated through the [[MatchChangeSettings|41-MatchChangeSettings]] packet.
This includes:

- Match Name
- Match Type
- Mode
- Scoring Type
- Team Type
- Freemod

With each update on the match settings, the match state will get updated by the server through the [[UpdateMatch|26-MatchUpdate]] packet. This also includes players inside the lobby.

### Beatmap

Beatmap settings can be changed by the current match host, through the [[MatchChangeBeatmap|50-MatchChangeBeatmap]] packet. Modern clients might also use the [[MatchChangeSettings|41-MatchChangeSettings]] packet.

### Mods

Mods can be changed with the [[MatchChangeMods|51-MatchChangeMods]] packet. Depending on if "Freemod" is active or not, the players can choose individual mods for themselves, which also get updated through that packet.

### Password

The match password can be changed by the host through the [[MatchChangePassword|90-MatchChangePassword]] packet.

### Locking & Changing slots

Client's can change their slot through the [[MatchChangeSlot|38-MatchChangeSlot]] packet, and match host's can lock/kick slots with the [[MatchLock|40-MatchLock]] packet.

### Transferring Host

The host can transfer the host privileges to another slot, using the [[MatchTransferHost|50-MatchTransferHost]] packet.

## Starting & Completing a Match

Clients can signal if they have a map or not through the [[MatchHasBeatmap|59-MatchHasBeatmap]] and [[MatchNoBeatmap|54-MatchNoBeatmap]] packets. The server will then update slots and send a [[UpdateMatch|26-MatchUpdate]] packet.

Clients can signal their readiness by using the [[MatchReady|39-MatchReady]] and [[MatchNotReady|55-MatchNotReady]] packets. The server will then update slots and send a [[UpdateMatch|26-MatchUpdate]] packet.

Once the match host sends a [[MatchStart|44-MatchStart]] packet, server will send a [[MatchStart|46-MatchStart]] packet to all players in the room. Clients will start loading the map, and once they are loaded, send a [[MatchLoadComplete|52-MatchLoadComplete]] packet. Once every player is loaded, the server will send a [[MatchAllPlayersLoaded|53-MatchAllPlayersLoaded]] packet and the beatmap will start playing. Since clients do not load a map while tabbed out, and some players can be AFK for long periods, it is recommended to start the match after a set period (bancho does this after 1 minute, which is way too long).

Clients can skip the intro of a beatmap by sending a [[MatchSkip|60-MatchSkip]] packet. Server will relay a [[MatchPlayerSkipped|81-MatchPlayerSkipped]] packet to let players know who wants to skip in the in-game leaderboard. Once all players want to skip, server will send a [[MatchSkip|61-MatchSkip]] packet, and clients will skip the intro.

Once a client has finished a map, it will send a [[MatchComplete|49-MatchComplete]] packet. Server will update the slot to add the "Complete" flag. Once all *Playing* players are done, server will send a [[MatchComplete|58-MatchComplete]] packet to the players, who will display match results.

## Playing a match

Clients will send [[MatchScoreUpdate|47-MatchScoreUpdate]] packets, and the server will relay them as [[MatchScoreUpdate|48-MatchScoreUpdate]] packets. Determining update frequency is left as an exercise to the reader.

## Special behavior

Some logic which you might expect to be server-side is actually client-side:
- If the server sends a match update without the player being present in any of the slot, the client will interpret this as getting kicked from the match
- If all players die, every player will stop the match and consider it completed
- In teams mode, if all clients on one team die, every player will stop the match and consider it completed
- [possibly more]

## Tag4

Be the hero to fill this in