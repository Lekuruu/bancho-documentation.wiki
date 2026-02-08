When the client has active spectators, it sends replay frames for them to view. (Read more at [[Spectating]])

| Size |       Datatype        | Description      |
|:----:|:---------------------:|:-----------------|
|      | [[ReplayFrameBundle]] | Spectator Frames |

The server broadcasts the frame bundle to all spectators via [[15 SpectateFrames]].
