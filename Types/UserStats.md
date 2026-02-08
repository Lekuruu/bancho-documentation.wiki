The following structure is used today:

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | UserId       |
|      | [[StatusUpdate]] | Status       |
|  8   |    sLongLong     | Ranked Score |
|  4   |      float       | Accuracy     |
|  4   |       sInt       | Play Count   |
|  8   |    sLongLong     | Total Score  |
|  4   |       sInt       | Rank         |
|  2   |      uShort      | PP           |

## History

In the original implementation **b282** (and **b337**), user stats used a "newstats" boolean to determine if current stats should be included. When newstats was false:

| Size |     Datatype     | Description      |
|:----:|:----------------:|:-----------------|
|  4   |       sInt       | UserId           |
|  1   |       bool       | Newstats (false) |
|      | [[StatusUpdate]] | Status           |

When newstats was true:

| Size |     Datatype     | Description     |
|:----:|:----------------:|:----------------|
|  4   |       sInt       | UserId          |
|  1   |       bool       | Newstats (true) |
|      |    [[String]]    | Username        |
|  8   |      sLong       | Ranked Score    |
|  4   |      float       | Accuracy        |
|  4   |       sInt       | Playcount       |
|  8   |      sLong       | Total Score     |
|  4   |       sInt       | Rank            |
|      |    [[String]]    | Avatar Filename |
|  1   |      uChar       | Timezone + 24   |
|      |    [[String]]    | City            |
|      | [[StatusUpdate]] | Status          |

> [!NOTE]
> The city should be left empty if the `Display City Location` is set to false in the [[Client Info|Login#client-info]].

> [!WARNING]
> On versions b501 and below, the maximum value for the total score was `17705429347`.
> This is because the `toNextLevel` array had a limit, which caused the bancho connection to crash when going over a certain total score value.

---

In **b338**, the "newstats" boolean was replaced with a "Completeness" enum, and the "Rank" datatype was changed to uShort:

|    Name    | Value |
|:----------:|:-----:|
| StatusOnly |   0   |
| Statistics |   1   |
|    Full    |   2   |

If the "Completeness" is set to `StatusOnly`, the following information is sent:

| Size |     Datatype     | Description |
|:----:|:----------------:|:------------|
|  4   |       sInt       | UserId      |
|  1   |   Completeness   |             |
|      | [[StatusUpdate]] | Status      |

If it's set to `Statistics`, it will contain this:

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | UserId       |
|  1   |   Completeness   |              |
|      | [[StatusUpdate]] | Status       |
|  8   |      sLong       | Ranked Score |
|  4   |      float       | Accuracy     |
|  4   |       sInt       | Playcount    |
|  8   |      sLong       | Total Score  |
|  2   |      uShort      | Rank         |

And if it's set to `Full`:

| Size |     Datatype     | Description     |
|:----:|:----------------:|:----------------|
|  4   |       sInt       | UserId          |
|  1   |   Completeness   |                 |
|      | [[StatusUpdate]] | Status          |
|  8   |      sLong       | Ranked Score    |
|  4   |      float       | Accuracy        |
|  4   |       sInt       | Playcount       |
|  8   |      sLong       | Total Score     |
|  2   |      uShort      | Rank            |
|      |    [[String]]    | Username        |
|      |    [[String]]    | Avatar Filename |
|  1   |      uChar       | Timezone + 24   |
|      |    [[String]]    | City            |
|  1   |      uChar       | Permissions     |
|  4   |      float       | Longitude       |
|  4   |      float       | Latitude        |

This format (with Completeness) was used until **b1717** and below.

---

In **b1788**, the user stats were split from user presence. The Completeness enum was dropped and a simpler format was used. The Rank datatype was changed back to sInt:

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | UserId       |
|      | [[StatusUpdate]] | Status       |
|  8   |    sLongLong     | Ranked Score |
|  4   |      float       | Accuracy     |
|  4   |       sInt       | Play Count   |
|  8   |    sLongLong     | Total Score  |
|  4   |       sInt       | Rank         |

As explained in [[the UserStats server packet documentation|11-UserStats]], the presence data is now sent separately via the [[UserPresence]] type.

---

In **b20120723** (protocol version 8), performance points (PP) were added:

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | UserId       |
|      | [[StatusUpdate]] | Status       |
|  8   |    sLongLong     | Ranked Score |
|  4   |      float       | Accuracy     |
|  4   |       sInt       | Play Count   |
|  8   |    sLongLong     | Total Score  |
|  4   |       sInt       | Rank         |
|  2   |      sShort      | PP           |

---

In **b20250306**, the PP datatype was changed from sShort to uShort due to players exceeding the signed 16-bit integer limit:

| Size |     Datatype     | Description  |
|:----:|:----------------:|:-------------|
|  4   |       sInt       | UserId       |
|      | [[StatusUpdate]] | Status       |
|  8   |    sLongLong     | Ranked Score |
|  4   |      float       | Accuracy     |
|  4   |       sInt       | Play Count   |
|  8   |    sLongLong     | Total Score  |
|  4   |       sInt       | Rank         |
|  2   |      uShort      | PP           |
