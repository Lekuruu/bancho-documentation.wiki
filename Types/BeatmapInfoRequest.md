A packet to request beatmap information and personal records.
The server will respond with the [[BeatmapInfoReply]] packet afterwards.

| Size |      Datatype      | Description         |
|:----:|:------------------:|:--------------------|
|  4   |        sInt        | Amount of Filenames |
|      | List of [[String]] | Filenames           |
|  4   |        sInt        | Amount of Ids       |
|      |    List of sInt    | Beatmap Ids         |

## History

The BeatmapInfoRequest was first introduced in **b354** with only filenames:

| Size |      Datatype      | Description         |
|:----:|:------------------:|:--------------------|
|  4   |        uInt        | Amount of Filenames |
|      | List of [[String]] | Filenames           |

---

**b490** added a list of beatmap IDs for requesting info by ID:

| Size |      Datatype      | Description         |
|:----:|:------------------:|:--------------------|
|  4   |        uInt        | Amount of Filenames |
|      | List of [[String]] | Filenames           |
|  4   |        uInt        | Amount of Ids       |
|      |    List of sInt    | Beatmap Ids         |