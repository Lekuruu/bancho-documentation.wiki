The current format for the bStatusUpdate looks like this:

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|  1   | [[Status]] | Status      |
|      | [[String]] | StatusText  |
|      | [[String]] | Beatmap MD5 |
|  4   |  [[Mods]]  | Mods        |
|  1   |  [[Mode]]  | Play Mode   |
|  4   |    sInt    | BeatmapId   |

> [!INFO]
> Mods got changed from size 2 to size 4 at protocol version 11

## History

In the earliest version **b282**, the status update included a conditional check based on the status value. If the status was not "Unknown" (7), it would read the remaining fields:

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|  1   | [[Status]] | Status      |
|      | [[String]] | *StatusText*  |
|      | [[String]] | *Beatmap MD5* |
|  2   |  [[Mods]]  | *Mods*        |

> [!IMPORTANT]
> Please also note the changes to the "Status" enum.
> The client's stats would only update if the "StatsUpdate" status (10) was set!

---

In **b338**, a "BeatmapUpdate" boolean was added, which determined whether the beatmap-related fields should be read:

| Size |  Datatype  | Description   |
|:----:|:----------:|:--------------|
|  1   | [[Status]] | Status        |
|  1   |    bool    | BeatmapUpdate |
|      | [[String]] | *StatusText*  |
|      | [[String]] | *Beatmap MD5* |
|  2   |  [[Mods]]  | *Mods*        |

The StatusText, Beatmap MD5, and Mods were only read if BeatmapUpdate was true.

---

In **b489**, the game mode was added (protocol version 1):

| Size |  Datatype  | Description   |
|:----:|:----------:|:--------------|
|  1   | [[Status]] | Status        |
|  1   |    bool    | BeatmapUpdate |
|      | [[String]] | *StatusText*  |
|      | [[String]] | *Beatmap MD5* |
|  2   |  [[Mods]]  | *Mods*        |
|  1   |  [[Mode]]  | *Play Mode*   |

---

In **b490**, the beatmap ID was added:

| Size |  Datatype  | Description   |
|:----:|:----------:|:--------------|
|  1   | [[Status]] | Status        |
|  1   |    bool    | BeatmapUpdate |
|      | [[String]] | *StatusText*  |
|      | [[String]] | *Beatmap MD5* |
|  2   |  [[Mods]]  | *Mods*        |
|  1   |  [[Mode]]  | *Play Mode*   |
|  4   |    sInt    | *BeatmapId*   |

---

In **b1788**, the BeatmapUpdate boolean was removed and the full status update is always sent:

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|  1   | [[Status]] | Status      |
|      | [[String]] | StatusText  |
|      | [[String]] | Beatmap MD5 |
|  2   |  [[Mods]]  | Mods        |
|  1   |  [[Mode]]  | Play Mode   |
|  4   |    sInt    | BeatmapId   |

---

In **b20120818**, the mods datatype was changed from a 2-byte uShort to a 4-byte uInt (protocol version 11):

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|  1   | [[Status]] | Status      |
|      | [[String]] | StatusText  |
|      | [[String]] | Beatmap MD5 |
|  4   |  [[Mods]]  | Mods        |
|  1   |  [[Mode]]  | Play Mode   |
|  4   |    sInt    | BeatmapId   |
