Will notify the client that a user is silenced and cannot receive messages.

A message will appear in red text, if you try to message the user: `<Username> has been silenced and is unable to respond to your messages right now.`

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[Message]] |   Message   |

This packet is sent when a user attempts to send a private message to a player who is currently silenced. The silenced user cannot respond until their silence period ends.