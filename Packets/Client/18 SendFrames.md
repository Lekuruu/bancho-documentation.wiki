When the client notices that spectators have joined, it will send this packet.
The server will then redirect the frames to all of the spectators with the [[15 SpectateFrames|SpectateFrames]] packet.

| Size |       Datatype        | Description      |
|:----:|:---------------------:|:-----------------|
|      | [[ReplayFrameBundle]] | Spectator Frames |