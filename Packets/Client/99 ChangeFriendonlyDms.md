| Size | Datatype |   Description    |
|:----:|:--------:|:----------------:|
|  1   |   sInt   | Enabled (1 or 0) |

Toggles the "Block private messages from non-friends" setting. It can be referred to as "Friend-only DMs" or "Stranger DMs". When enabled, only users on the client's friend list can send private messages. The server updates the client's setting, without sending back a response.

When someone tries to DM a user with friend-only DMs enabled and they're not a friend, they receive [[100 UserDmBlocked]].