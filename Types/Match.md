The bMatch type has changed a lot over the years. The current format looks like this:

| Size |  Datatype  | Description                                  |
|:----:|:----------:|:---------------------------------------------|
|  2   |   sShort   | MatchId                                      |
|  1   |    bool    | In Progress                                  |
|  1   |    char    | Match Type                                   |
|  4   |    sInt    | Mods                                         |
|      | [[String]] | Name                                         |
|      | [[String]] | Password                                     |
|      | [[String]] | Beatmap Text                                 |
|  4   |    sInt    | BeatmapId                                    |
|      | [[String]] | Beatmap Checksum                             |
|  16  | char * 16  | Slot Status for each Slot                    |
|  16  | char * 16  | Slot Team for each Slot                      |
|      | sInt * n   | PlayerId for each non-empty\* Slot           |
|  4   |    sInt    | PlayerId of Host                             |
|  1   |    char    | Mode                                         |
|  1   |    char    | Scoring Type                                 |
|  1   |    char    | Team Type                                    |
|  1   |    bool    | Freemod                                      |
|  64  | sInt * 16  | Mods for each Slot (only if freemod is true) |
|  4   |    sInt    | Match Seed for the osu!mania "Random" mod    |

*According to the slot status, "non-empty" would refer to (NotReady | Ready | NoMap | Playing | Complete). Depending on version, clients might also read the PlayerId even if the slot is empty.

---

In b20140522.10, the multiplayer slot size was changed from 8 to 16, if the server set the protocol version to 19. In b20150915.1cuttingedge, the slot size was hard-coded to 16, which removed the protocol version check.

So before the b20140522.10 update, the match type only read 8 slots:

| Size |  Datatype  | Description                                  |
|:----:|:----------:|:---------------------------------------------|
|  2   |   sShort   | MatchId                                      |
|  1   |    bool    | In Progress                                  |
|  1   |    char    | Match Type                                   |
|  4   |    sInt    | Mods                                         |
|      | [[String]] | Name                                         |
|      | [[String]] | Password                                     |
|      | [[String]] | Beatmap Text                                 |
|  4   |    sInt    | BeatmapId                                    |
|      | [[String]] | Beatmap Checksum                             |
|  8   |  char * 8  | Slot Status for each Slot                    |
|  8   |  char * 8  | Slot Team for each Slot                      |
|  32  |  sInt * 8  | PlayerId for each Slot                       |
|  4   |    sInt    | PlayerId of Host                             |
|  1   |    char    | Mode                                         |
|  1   |    char    | Scoring Type                                 |
|  1   |    char    | Team Type                                    |
|  1   |    bool    | Freemod                                      |
|  32  |  sInt * 8  | Mods for each Slot (only if freemod is true) |
|  4   |    sInt    | Match Seed for the osu!mania "Random" mod    |

---

In **b20120812**, some datatypes were changed and freemod is not supported anymore:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Password                  |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  8   |  char * 8  | Slot Team for each Slot   |
|  32  |  sInt * 8  | PlayerId for each Slot    |
|  4   |    sInt    | PlayerId of Host          |
|  1   |    char    | Mode                      |
|  1   |    char    | Scoring Type              |
|  1   |    char    | Team Type                 |

---

In **b590**, match passwords are not supported anymore:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  8   |  char * 8  | Slot Team for each Slot   |
|  32  |  sInt * 8  | PlayerId for each Slot    |
|  4   |    sInt    | PlayerId of Host          |
|  1   |    char    | Mode                      |
|  1   |    char    | Scoring Type              |
|  1   |    char    | Team Type                 |

---

In **b553**, teams per slot are not supported anymore, i.e. the teams were assigned manually by the server:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  32  |  sInt * 8  | PlayerId for each Slot    |
|  4   |    sInt    | PlayerId of Host          |
|  1   |    char    | Mode                      |
|  1   |    char    | Scoring Type              |
|  1   |    char    | Team Type                 |

---

In **b535**, teams & custom scoring modes are not supported anymore:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  32  |  sInt * 8  | PlayerId for each Slot    |
|  4   |    sInt    | PlayerId of Host          |
|  1   |    char    | Mode                      |

---

In **b483**, custom modes are not supported anymore:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  32  |  sInt * 8  | PlayerId for each Slot    |
|  4   |    sInt    | PlayerId of Host          |

---

In **b399**, the host id is not present anymore:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  1   |    char    | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  2   |   uShort   | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  32  |  sInt * 8  | PlayerId for each Slot    |

---

In **b323**, the slot status was changed to a boolean bitflag:

| Size |  Datatype  | Description                     |
|:----:|:----------:|:--------------------------------|
|  1   |    char    | MatchId                         |
|  1   |    bool    | In Progress                     |
|  1   |    char    | Match Type                      |
|  2   |   uShort   | Mods                            |
|      | [[String]] | Name                            |
|      | [[String]] | Beatmap Text                    |
|  4   |    sInt    | BeatmapId                       |
|      | [[String]] | Beatmap Checksum                |
|  1   |    char    | Flag "is open" for each slot    |
|  1   |    char    | Flag "has player" for each slot |
|  1   |    char    | Flag "is ready" for each slot   |
|  32  |  sInt * 8  | PlayerId for each Slot          |

An implementation of the "Flags" could look like this:

```python
def write_boolean_flag(bools: List[bool]):
    byte = 0
    for index in range(len(bools)-1, -1, -1):
        if bools[index]:
            byte |= 1
        if index > 0:
            byte = byte << 1
    return byte
```