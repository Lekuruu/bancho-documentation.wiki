| Size |   Datatype   | Description |
|:----:|:------------:|:------------|
|  2   |    uShort    | Length      |
|      | List of sInt | Int List    |

## History

The IntList was first introduced in **b452** with a sInt length prefix:

| Size |   Datatype   | Description |
|:----:|:------------:|:------------|
|  4   |     sInt     | Length      |
|      | List of sInt | Int List    |

---

In **b1788**, the length prefix was changed to uShort:

| Size |   Datatype   | Description |
|:----:|:------------:|:------------|
|  2   |    uShort    | Length      |
|      | List of sInt | Int List    |