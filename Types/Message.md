| Size |  Datatype  | Description              |
|:----:|:----------:|:-------------------------|
|      | [[String]] | Sender (Name)            |
|      | [[String]] | Message                  |
|      | [[String]] | Target (Channel or User) |
|  4   |    sInt    | SenderId (UserId)        |

## History

Messages were first introduced in **b282** as a simple structure. The client sends only the content:

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|      | [[String]] | Content     |

Server-sent messages include sender and content:

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|      | [[String]] | Sender      |
|      | [[String]] | Content     |

---

**b294** added private messages. Server-sent messages for private messages include:

| Size | Datatype | Description       |
|:----:|:--------:|:------------------|
|      | [[String]] | Sender          |
|      | [[String]] | Content         |
|  1   |   bool   | Is Direct Message |

---

**b320** added support for multiple channels, using the full message structure (sender, content, target) for both read and write:

| Size |  Datatype  | Description              |
|:----:|:----------:|:-------------------------|
|      | [[String]] | Sender (Name)            |
|      | [[String]] | Message                  |
|      | [[String]] | Target (Channel or User) |

---

**b20121225** added the sender's user ID (protocol version 15), so the client can request the user's presence if not available:

| Size |  Datatype  | Description              |
|:----:|:----------:|:-------------------------|
|      | [[String]] | Sender (Name)            |
|      | [[String]] | Message                  |
|      | [[String]] | Target (Channel or User) |
|  4   |    sInt    | SenderId (UserId)        |
