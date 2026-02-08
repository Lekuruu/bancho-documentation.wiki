This will send an update for a match to the client.

| Size | Datatype  | Description |
|:----:|:---------:|:-----------:|
|      | [[Match]] | Match Data  |

This packet is sent to update the match state whenever:
- A player joins or leaves the match
- A player changes their slot or team
- A player changes their ready status
- The host changes match settings (beatmap, mods, mode, etc.)
- A player reports having/not having the beatmap
- Slot locks are toggled
- The match host changes
