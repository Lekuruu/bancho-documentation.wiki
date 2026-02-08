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

## History

The match type was introduced in **b298** as the first multiplayer implementation. The slot statuses were encoded as boolean bitflags:

| Size |  Datatype  | Description                     |
|:----:|:----------:|:--------------------------------|
|  1   |    char    | MatchId                         |
|  1   |    char    | Match Type                      |
|      | [[String]] | Name                            |
|      | [[String]] | Beatmap Text                    |
|  4   |    sInt    | BeatmapId                       |
|      | [[String]] | Beatmap Checksum                |
|  1   |    char    | Flag "is open" for each slot    |
|  1   |    char    | Flag "has player" for each slot |
|  1   |    char    | Flag "is ready" for each slot   |
|      | sInt * n   | PlayerId for each occupied Slot |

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

---

In **b312**, the "In Progress" boolean was added:

| Size |  Datatype  | Description                     |
|:----:|:----------:|:--------------------------------|
|  1   |    char    | MatchId                         |
|  1   |    bool    | In Progress                     |
|  1   |    char    | Match Type                      |
|      | [[String]] | Name                            |
|      | [[String]] | Beatmap Text                    |
|  4   |    sInt    | BeatmapId                       |
|      | [[String]] | Beatmap Checksum                |
|  1   |    char    | Flag "is open" for each slot    |
|  1   |    char    | Flag "has player" for each slot |
|  1   |    char    | Flag "is ready" for each slot   |
|      | sInt * n   | PlayerId for each occupied Slot |

---

In **b323**, mods support was added:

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
|      | sInt * n   | PlayerId for each occupied Slot |

---

In **b334**, the slot status was changed from boolean bitflags to a byte per slot, and the player id is now written for every slot (even empty ones):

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

In **b402**, the Host ID was added to support host transfer:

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

In **b470**, support for multiple game modes was added:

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

In **b535**, Scoring Type and Team Type were added (protocol version 3):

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

In **b558**, Slot Teams were added (protocol version 4):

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

In **b591**, match passwords were added:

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

In **b20120812**, after the bancho rewrite, multiple datatypes were changed. The MatchId became a short, Mods became a 4-byte int, and the PlayerId is now only written for non-empty slots:

| Size |  Datatype  | Description               |
|:----:|:----------:|:--------------------------|
|  2   |   sShort   | MatchId                   |
|  1   |    bool    | In Progress               |
|  1   |    char    | Match Type                |
|  4   |    sInt    | Mods                      |
|      | [[String]] | Name                      |
|      | [[String]] | Password                  |
|      | [[String]] | Beatmap Text              |
|  4   |    sInt    | BeatmapId                 |
|      | [[String]] | Beatmap Checksum          |
|  8   |  char * 8  | Slot Status for each Slot |
|  8   |  char * 8  | Slot Team for each Slot   |
|      | sInt * n   | PlayerId for each non-empty Slot |
|  4   |    sInt    | PlayerId of Host          |
|  1   |    char    | Mode                      |
|  1   |    char    | Scoring Type              |
|  1   |    char    | Team Type                 |

---

In **b20130118**, freemod support was added (protocol version 16):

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
|      | sInt * n   | PlayerId for each non-empty Slot             |
|  4   |    sInt    | PlayerId of Host                             |
|  1   |    char    | Mode                                         |
|  1   |    char    | Scoring Type                                 |
|  1   |    char    | Team Type                                    |
|  1   |    bool    | Freemod                                      |
|  32  |  sInt * 8  | Mods for each Slot (only if freemod is true) |

---

In **b20130418**, the match seed was added for the osu!mania "Random" mod (protocol version 18):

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
|      | sInt * n   | PlayerId for each non-empty Slot             |
|  4   |    sInt    | PlayerId of Host                             |
|  1   |    char    | Mode                                         |
|  1   |    char    | Scoring Type                                 |
|  1   |    char    | Team Type                                    |
|  1   |    bool    | Freemod                                      |
|  32  |  sInt * 8  | Mods for each Slot (only if freemod is true) |
|  4   |    sInt    | Match Seed for the osu!mania "Random" mod    |

---

In **b20140522.10**, the multiplayer slot size was changed from 8 to 16, if the server set the protocol version to 19. In b20150915.1cuttingedge, the slot size was hard-coded to 16, which removed the protocol version check:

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
|      | sInt * n   | PlayerId for each non-empty Slot             |
|  4   |    sInt    | PlayerId of Host                             |
|  1   |    char    | Mode                                         |
|  1   |    char    | Scoring Type                                 |
|  1   |    char    | Team Type                                    |
|  1   |    bool    | Freemod                                      |
|  64  | sInt * 16  | Mods for each Slot (only if freemod is true) |
|  4   |    sInt    | Match Seed for the osu!mania "Random" mod    |