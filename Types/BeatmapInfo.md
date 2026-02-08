This type contains information about a beatmap, and the user's personal records on the map.

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|  2   |   sShort   | Id           |
|  4   |    sInt    | BeatmapId    |
|  4   |    sInt    | BeatmapSetId |
|  4   |    sInt    | ThreadId     |
|  1   |    char    | Ranked       |
|  1   | [[Grade]]  | OsuRank      |
|  1   | [[Grade]]  | FruitsRank   |
|  1   | [[Grade]]  | TaikoRank    |
|  1   | [[Grade]]  | ManiaRank    |
|      | [[String]] | Beatmap MD5  |


> [!NOTE]
> The "Ranked" value contains the submission status:
>
> - 1: Ranked
> - 2: Approved
> - 3: Pending

> [!NOTE]
> The "Id" is the index of the requested filename, or `-1` if it was a requested BeatmapId.

## History

The BeatmapInfo type was introduced in **b354**:

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|  2   |   sShort   | Id           |
|  4   |    sInt    | BeatmapId    |
|  4   |    sInt    | BeatmapSetId |
|  4   |    sInt    | ThreadId     |
|  1   |    bool    | IsRanked     |
|  1   | [[Grade]]  | OsuRank      |
|      | [[String]] | Beatmap MD5  |

---

In **b388**, the IsRanked boolean was changed to a ranked status integer:

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|  2   |   sShort   | Id           |
|  4   |    sInt    | BeatmapId    |
|  4   |    sInt    | BeatmapSetId |
|  4   |    sInt    | ThreadId     |
|  1   |    char    | Ranked       |
|  1   | [[Grade]]  | OsuRank      |
|      | [[String]] | Beatmap MD5  |

---

In **b504** (protocol version 2), the Fruits (Catch the Beat) and Taiko ranks were added:

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|  2   |   sShort   | Id           |
|  4   |    sInt    | BeatmapId    |
|  4   |    sInt    | BeatmapSetId |
|  4   |    sInt    | ThreadId     |
|  1   |    char    | Ranked       |
|  1   | [[Grade]]  | OsuRank      |
|  1   | [[Grade]]  | FruitsRank   |
|  1   | [[Grade]]  | TaikoRank    |
|      | [[String]] | Beatmap MD5  |

---

In **b20121028** (protocol version 12), the osu!mania rank was added:

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|  2   |   sShort   | Id           |
|  4   |    sInt    | BeatmapId    |
|  4   |    sInt    | BeatmapSetId |
|  4   |    sInt    | ThreadId     |
|  1   |    char    | Ranked       |
|  1   | [[Grade]]  | OsuRank      |
|  1   | [[Grade]]  | FruitsRank   |
|  1   | [[Grade]]  | TaikoRank    |
|  1   | [[Grade]]  | ManiaRank    |
|      | [[String]] | Beatmap MD5  |