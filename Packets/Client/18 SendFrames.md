When the client notices that spectators have joined, it will send this packet.
The server will then redirect the frames to all of the spectators with the [[SpectateFrames|15 SpectateFrames]] packet.

| Size |       Datatype        | Description      |
|:----:|:---------------------:|:-----------------|
|      | [[ReplayFrameBundle]] | Spectator Frames |