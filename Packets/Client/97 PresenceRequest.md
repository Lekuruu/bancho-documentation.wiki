| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[IntList]] |  PlayerIds  |

Requests presence information for specific players. The server iterates through the player ID list (limited to 256 players) and sends [[83 UserPresence]] for each valid online player.