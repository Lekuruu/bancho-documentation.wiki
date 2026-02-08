Removes a user from the client's friend list.

| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | UserId      |

The server:
- Validates the target exists and is currently a friend
- Deletes the entry from the database
- Sends [[72 FriendsList]] with the updated friend list
