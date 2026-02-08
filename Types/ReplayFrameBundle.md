| Size |         Datatype          | Description           |
|:----:|:-------------------------:|:----------------------|
|  4   |           sInt            | "Extra"               |
|  2   |          uShort           | Bundle Length         |
|      |  List of [[ReplayFrame]]  | List of Replay Frames |
|  1   |     [[ReplayAction]]      | Replay Action         |
|      | [[ScoreFrame]] (Optional) | ScoreFrame (Optional) |
|  2   |          uShort           | Sequence              |

> [!NOTE]
> "Extra" is used for either the user id that the user is spectating, or the seed the user has for the osu!mania Random mod.

## History

The ReplayFrameBundle was introduced in **b282** with a simple format (no ScoreFrame):

| Size |         Datatype          | Description           |
|:----:|:-------------------------:|:----------------------|
|  2   |          uShort           | Frame Count           |
|      |  List of [[ReplayFrame]]  | List of Replay Frames |
|  1   |     [[ReplayAction]]      | Replay Action         |

---

In **b294**, the ScoreFrame was added as an optional field at the end:

| Size |         Datatype          | Description           |
|:----:|:-------------------------:|:----------------------|
|  2   |          uShort           | Bundle Length         |
|      |  List of [[ReplayFrame]]  | List of Replay Frames |
|  1   |     [[ReplayAction]]      | Replay Action         |
|      | [[ScoreFrame]] (Optional) | ScoreFrame (Optional) |

---

In **b20130418** (protocol version 18), the "Extra" field was added for the osu!mania Random mod seed:

| Size |         Datatype          | Description           |
|:----:|:-------------------------:|:----------------------|
|  4   |           sInt            | "Extra"               |
|  2   |          uShort           | Bundle Length         |
|      |  List of [[ReplayFrame]]  | List of Replay Frames |
|  1   |     [[ReplayAction]]      | Replay Action         |
|      | [[ScoreFrame]] (Optional) | ScoreFrame (Optional) |

---

In **b20160404**, a sequence number was added at the end to allow for replaying frames:

| Size |         Datatype          | Description           |
|:----:|:-------------------------:|:----------------------|
|  4   |           sInt            | "Extra"               |
|  2   |          uShort           | Bundle Length         |
|      |  List of [[ReplayFrame]]  | List of Replay Frames |
|  1   |     [[ReplayAction]]      | Replay Action         |
|      | [[ScoreFrame]] (Optional) | ScoreFrame (Optional) |
|  2   |          uShort           | Sequence              |
