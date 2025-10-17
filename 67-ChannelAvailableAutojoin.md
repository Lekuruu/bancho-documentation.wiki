This packet will make the client join the channel automatically, without the user having to select it from the channel listing.

| Size |  Datatype   |   Description    |
|:----:|:-----------:|:----------------:|
|      | [[String]]  |   Channel Name   |
|      | [[String]]  |   Channel Topic  |
|  2   |    s16      |   User Count     |

## Version Differences

Before `b20120725` (or protocol version `9`), the packet only contained the channel name:

| Size |  Datatype   |   Description    |
|:----:|:-----------:|:----------------:|
|      | [[String]]  |   Channel Name   |