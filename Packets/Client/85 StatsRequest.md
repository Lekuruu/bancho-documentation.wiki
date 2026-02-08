| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[IntList]] |  PlayerIds  |

Requests stats for the specified players. The server iterates through the player ID list (limited to 32 players), and sends [[11 UserStats]] for each valid online player.

> [!NOTE]
> The client should **not** receive their own stats, otherwise the mode selection in F9 will not work.
