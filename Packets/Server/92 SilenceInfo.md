This would contain the amount of time the player is silenced. This would prevent
the player from sending messages, and would also make them unable to switch accounts, until they are unsilenced.

| Size | Datatype | Description     |
|:----:|:--------:|:----------------|
|  4   |   sInt   | Time in seconds |

> [!NOTE]
> When sending a combination of the `-3` [[Login Reply|5 LoginReply]] and the silence info packet, the client will not connect to bancho until the silence period is over.  
> The user would receive the message "Your client has been locked due to inappropriate behavior. Please wait until your infringement is over."

