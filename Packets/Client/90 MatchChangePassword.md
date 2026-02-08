| Size | Datatype  | Description    |
|:----:|:---------:|:---------------|
|      | [[Match]] | Match Settings |

Only the host can use this packet. The password is extracted from the Match type. The server updates the match password and broadcasts [[26 MatchUpdate]] to all players. An empty password removes the password requirement.