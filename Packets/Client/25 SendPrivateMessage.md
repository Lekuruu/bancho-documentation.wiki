As the name suggests, the client wants to send a private message to another client.

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[Message]] |   Message   |

The server performs several checks before delivering the message:
- If the sender is silenced, the message is dropped
- If the target is silenced, responds with [[101 TargetIsSilenced]]
- If the target is blocking the sender (or vice versa), responds with [[100 UserDmBlocked]]
- If the target has friend-only DMs enabled and the sender is not a friend, responds with [[100 UserDmBlocked]]
- Rate limiting is applied to prevent spam

If the target has an away message set, the server sends the away message back to the sender. Messages starting with `!` are treated as bot commands, which are handled by [[BanchoBot]].

The message content goes through chat-filters and is truncated if necessary, then delivered to the target via [[7 SendMessage]] and stored in the database.