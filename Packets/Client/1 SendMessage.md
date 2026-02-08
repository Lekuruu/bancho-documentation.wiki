The client wants to send a message to a channel.

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[Message]] |   Message   |

The server resolves the target channel from the message (special channels like `#spectator` and `#multiplayer` are mapped to context-specific channels). Messages starting with `/me` are converted to the 'ACTION' format.

If the channel doesn't exist or the client has not joined it, the server responds with [[66 ChannelRevoked]]. Otherwise, the message is broadcast to all users in the channel via [[7 SendMessage]].