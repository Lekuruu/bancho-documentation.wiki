| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  4   |   sInt   | UserId      |

Adds the specified user to the client's friend list. The server:
- Validates the target exists and isn't already a friend
- Prevents adding themselves as a friend
- Creates the entry in the database
- Sends [[72 FriendsList]] with the updated friend list