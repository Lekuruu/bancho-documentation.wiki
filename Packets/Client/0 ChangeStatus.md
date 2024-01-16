This packet will ask the server to change the client's status.

| Size |     Datatype     | Description  |
|:----:|:----------------:|:------------:|
|      | [[StatusUpdate]] | StatusUpdate |

Depending on the version, the server then has to send a status update to every user online. The only exception is for clients that are requesting the user stats from the server. See more about that in [[95 UserPresenceSingle]].