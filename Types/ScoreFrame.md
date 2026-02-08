| Size | Datatype | Description                            |
|:----:|:--------:|:---------------------------------------|
|  4   |   sInt   | Time                                   |
|  1   |   char   | slotId                                 |
|  2   |  uShort  | count300                               |
|  2   |  uShort  | count100                               |
|  2   |  uShort  | count50                                |
|  2   |  uShort  | countGeki                              |
|  2   |  uShort  | countKatu                              |
|  2   |  uShort  | countMiss                              |
|  4   |   sInt   | Total Score                            |
|  2   |  uShort  | maxCombo                               |
|  2   |  uShort  | currentCombo                           |
|  1   |   bool   | Perfect                                |
|  1   |   char   | currentHP                              |
|  1   |   char   | tagByte                                |
|  1   |   bool   | scorev2Enabled                         |
|  8   |  double  | comboPortion (only if scorev2 enabled) |
|  8   |  double  | bonusPortion (only if scorev2 enabled) |

> [!NOTE]
> The slotId is only used in multiplayer, and is used to identify a slot on the client side.
> The server has to set that value manually.

> [!NOTE]
> The tagByte is used in multiplayer, to display if the user hit a 300, 100, 50 or missed.
> This was introduced in the first version with the tag gamemode.

## History

The ScoreFrame type was introduced in **b294** as part of spectating/multiplayer. The original format included a checksum instead of time:

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|      | [[String]] | Checksum     |
|  1   |    char    | slotId       |
|  2   |   uShort   | count300     |
|  2   |   uShort   | count100     |
|  2   |   uShort   | count50      |
|  2   |   uShort   | countGeki    |
|  2   |   uShort   | countKatu    |
|  2   |   uShort   | countMiss    |
|  4   |    sInt    | Total Score  |
|  2   |   uShort   | maxCombo     |
|  2   |   uShort   | currentCombo |
|  1   |    bool    | Perfect      |
|  1   |    char    | currentHP    |

---

In **b296**, the Time field was added (while keeping the checksum):

| Size |  Datatype  | Description  |
|:----:|:----------:|:-------------|
|      | [[String]] | Checksum     |
|  4   |    sInt    | Time         |
|  1   |    char    | slotId       |
|  2   |   uShort   | count300     |
|  2   |   uShort   | count100     |
|  2   |   uShort   | count50      |
|  2   |   uShort   | countGeki    |
|  2   |   uShort   | countKatu    |
|  2   |   uShort   | countMiss    |
|  4   |    sInt    | Total Score  |
|  2   |   uShort   | maxCombo     |
|  2   |   uShort   | currentCombo |
|  1   |    bool    | Perfect      |
|  1   |    char    | currentHP    |

---

In **b334**, the checksum was removed:

| Size | Datatype | Description  |
|:----:|:--------:|:-------------|
|  4   |   sInt   | Time         |
|  1   |   char   | slotId       |
|  2   |  uShort  | count300     |
|  2   |  uShort  | count100     |
|  2   |  uShort  | count50      |
|  2   |  uShort  | countGeki    |
|  2   |  uShort  | countKatu    |
|  2   |  uShort  | countMiss    |
|  4   |   sInt   | Total Score  |
|  2   |  uShort  | maxCombo     |
|  2   |  uShort  | currentCombo |
|  1   |   bool   | Perfect      |
|  1   |   char   | currentHP    |

---

In **b535**, the tagByte was added for tag gamemode support:

| Size | Datatype | Description  |
|:----:|:--------:|:-------------|
|  4   |   sInt   | Time         |
|  1   |   char   | slotId       |
|  2   |  uShort  | count300     |
|  2   |  uShort  | count100     |
|  2   |  uShort  | count50      |
|  2   |  uShort  | countGeki    |
|  2   |  uShort  | countKatu    |
|  2   |  uShort  | countMiss    |
|  4   |   sInt   | Total Score  |
|  2   |  uShort  | maxCombo     |
|  2   |  uShort  | currentCombo |
|  1   |   bool   | Perfect      |
|  1   |   char   | currentHP    |
|  1   |   char   | tagByte      |

---

In **b20151106**, the ScoreV2 fields were added:

| Size | Datatype | Description                            |
|:----:|:--------:|:---------------------------------------|
|  4   |   sInt   | Time                                   |
|  1   |   char   | slotId                                 |
|  2   |  uShort  | count300                               |
|  2   |  uShort  | count100                               |
|  2   |  uShort  | count50                                |
|  2   |  uShort  | countGeki                              |
|  2   |  uShort  | countKatu                              |
|  2   |  uShort  | countMiss                              |
|  4   |   sInt   | Total Score                            |
|  2   |  uShort  | maxCombo                               |
|  2   |  uShort  | currentCombo                           |
|  1   |   bool   | Perfect                                |
|  1   |   char   | currentHP                              |
|  1   |   char   | tagByte                                |
|  1   |   bool   | scorev2Enabled                         |
|  8   |  double  | comboPortion (only if scorev2 enabled) |
|  8   |  double  | bonusPortion (only if scorev2 enabled) |