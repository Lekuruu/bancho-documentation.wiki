This packet informs the client that a user has been silenced.

| Size | Datatype | Description |
|:----:|:--------:|:-----------:|
|  4   |   sInt   |   UserId    |

This packet is broadcasted when a user is silenced by a moderator.  The client uses this information to remove public messages previously sent by the user.
