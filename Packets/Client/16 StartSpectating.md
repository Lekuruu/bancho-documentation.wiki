The client wants to spectate a user. (Read more at [[Spectating]])

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|  4   |    sInt     |   UserId    |

The server performs several operations:
- If the client is already spectating someone, they are removed from that spectator list first
- The client is added to the target's spectator list
- The target receives [[13 SpectatorJoined]] with the client's user ID
- All fellow spectators receive [[42 FellowSpectatorJoined]] to notify them of the new spectator
- The client receives [[42 FellowSpectatorJoined]] for each existing spectator
- The client joins the target's `#spectator` channel (with [[67 ChannelAvailableAutojoin]])
- If the target hasn't joined their own `#spectator` channel yet, they are added as well
