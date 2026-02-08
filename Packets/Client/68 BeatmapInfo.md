| Size |        Datatype        | Description |
|:----:|:----------------------:|:------------|
|      | [[BeatmapInfoRequest]] | Request     |

Requests status & personal best grades for beatmaps. The request can contain beatmap IDs and/or filenames.

The server processes the request, looking up each beatmap in the database. For each found beatmap, it retrieves the player's personal best grade in all four game modes.

Responds with [[69 BeatmapInfoReply]] containing the beatmap info (ranked status, personal grades per mode) for all found beatmaps.