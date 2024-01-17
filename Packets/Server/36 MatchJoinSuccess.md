This packet will be sent after the client requested to join, or create a match, depending on if it was successful.
If it was not successful, the [[MatchJoinFail|37 MatchJoinFail]] packet will get sent instead.

| Size | Datatype  | Description |
|:----:|:---------:|:-----------:|
|      | [[Match]] | Match Data  |