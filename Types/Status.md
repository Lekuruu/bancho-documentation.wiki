The current enum for the Status looks like this:

|     Name     | Value |
|:------------:|:-----:|
|     Idle     |   0   |
|     Afk      |   1   |
|   Playing    |   2   |
|   Editing    |   3   |
|   Modding    |   4   |
| Multiplayer  |   5   |
|   Watching   |   6   |
|   Unknown    |   7   |
|   Testing    |   8   |
|  Submitting  |   9   |
|    Paused    |  10   |
|    Lobby     |  11   |
| Multiplaying |  12   |
|  OsuDirect   |  13   |

## History

In the original implementation (**b282** through early **b1700** era), the enum had a "StatsUpdate" value instead of "Paused", and the client's stats would **only update** if the "StatsUpdate" status was set:

|    Name     | Value |
|:-----------:|:-----:|
|    Idle     |   0   |
|     Afk     |   1   |
|   Playing   |   2   |
|   Editing   |   3   |
|   Modding   |   4   |
| Multiplayer |   5   |
|  Watching   |   6   |
|   Unknown   |   7   |
|   Testing   |   8   |
| Submitting  |   9   |
| StatsUpdate |  10   |
|   Paused    |  11   |
|    Lobby    |  12   |

---

In later versions, the "StatsUpdate" status was removed and "Paused" was shifted to value 10. The "Multiplaying" and "OsuDirect" statuses were also added.