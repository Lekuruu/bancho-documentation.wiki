The current format for the User Presence looks like this:

| Size |  Datatype  | Description              |
|:----:|:----------:|:-------------------------|
|  4   |    sInt    | UserId                   |
|      | [[String]] | Username                 |
|  1   |    char    | Timezone + 24            |
|  1   |    char    | CountryId                |
|  1   |    char    | Permissions \| Mode << 5 |
|  4   |   float    | Longitude                |
|  4   |   float    | Latitude                 |
|  4   |    sInt    | Rank                     |

> [!NOTE]
> The "CountryId", is the index of a country inside [this list](https://github.com/osuTitanic/common/blob/main/constants/country.py).

> [!NOTE]
> The `Permissions | Mode << 5` operation packs the permissions and mode values into a single character by shifting the mode value 5 bits to the left and performing a bitwise OR with the permissions.

## History

The UserPresence type was introduced in **b1788** when user stats were split into presence and stats. The original format was:

| Name | Value | Description |
|:----:|:-----:|:------------|
| None |   0   | No avatar   |
| Png  |   1   | PNG format  |
| Jpg  |   2   | JPG format  |

| Size |    Datatype     | Description   |
|:----:|:---------------:|:--------------|
|  4   |      sInt       | UserId        |
|      |   [[String]]    | Username      |
|  1   | AvatarExtension |               |
|  1   |      char       | Timezone + 24 |
|      |   [[String]]    | CountryString |
|  1   |      char       | Permissions   |
|  4   |      float      | Longitude     |
|  4   |      float      | Latitude      |

---

In **b1796**, the country was changed from a string to an index:

| Size |    Datatype     | Description   |
|:----:|:---------------:|:--------------|
|  4   |      sInt       | UserId        |
|      |   [[String]]    | Username      |
|  1   | AvatarExtension |               |
|  1   |      char       | Timezone + 24 |
|  1   |      char       | CountryId     |
|      |   [[String]]    | City          |
|  1   |      char       | Permissions   |
|  4   |      float      | Longitude     |
|  4   |      float      | Latitude      |

---

In **b1797** (protocol version 7), the Rank field was added:

| Size |    Datatype     | Description   |
|:----:|:---------------:|:--------------|
|  4   |      sInt       | UserId        |
|      |   [[String]]    | Username      |
|  1   | AvatarExtension |               |
|  1   |      char       | Timezone + 24 |
|  1   |      char       | CountryId     |
|      |   [[String]]    | City          |
|  1   |      char       | Permissions   |
|  4   |      float      | Longitude     |
|  4   |      float      | Latitude      |
|  4   |      sInt       | Rank          |

---

In **b20121203**, the format was optimized by removing the AvatarExtension and City fields. The Permissions and Mode were packed into a single byte:

| Size |  Datatype  | Description              |
|:----:|:----------:|:-------------------------|
|  4   |    sInt    | UserId                   |
|      | [[String]] | Username                 |
|  1   |    char    | Timezone + 24            |
|  1   |    char    | CountryId                |
|  1   |    char    | Permissions \| Mode << 5 |
|  4   |   float    | Longitude                |
|  4   |   float    | Latitude                 |
|  4   |    sInt    | Rank                     |