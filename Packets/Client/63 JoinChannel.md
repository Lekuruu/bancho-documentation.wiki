The client requests to join a chat channel.

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|      | [[String]] | Channel Name |

Special channel names like `#spectator` and `#multiplayer` are resolved to the appropriate context-specific channels.

If the channel exists and the client has permission to join, the server adds them to the channel and responds with [[64 ChannelJoinSuccess]]. If the channel doesn't exist or the client lacks permission, the server responds with [[66 ChannelRevoked]].

Client-side channels like `#userlog` and `#highlight` are automatically acknowledged without server-side tracking.