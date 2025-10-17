This packet will add a channel to the channel listing.  
If the channel happens to be `#osu`, the client will join it automatically.

| Size |  Datatype   |   Description    |
|:----:|:-----------:|:----------------:|
|      | [[String]]  |   Channel Name   |
|      | [[String]]  |   Channel Topic  |
|   2  |    s16      |   User Count     |

## Version Differences

Before `b20120725` (or protocol version `9`), the packet only contained the channel name:

| Size |  Datatype   |   Description    |
|:----:|:-----------:|:----------------:|
|      | [[String]]  |   Channel Name   |