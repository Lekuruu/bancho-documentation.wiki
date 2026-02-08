| Size |    Datatype    | Description |
|:----:|:--------------:|:------------|
|  28  | [[ScoreFrame]] | ScoreFrame  |

Sent periodically during multiplayer gameplay to update the player's score.  
The server stores the score frame data, assigns the player's slot ID to the frame, and broadcasts it to other players in the match via [[48 MatchScoreUpdate]].