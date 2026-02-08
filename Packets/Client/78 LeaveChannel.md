The client requests to leave a channel.

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|      | [[String]] | Channel Name |

The server removes the client from the channel's user list. Like [[63 JoinChannel]], special channel names like `#spectator` and `#multiplayer` are resolved to context-specific channels.