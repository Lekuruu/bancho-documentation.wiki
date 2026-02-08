Sets or clears the client's away message, which takes inspiration from the [IRC counterpart](https://en.wikipedia.org/wiki/List_of_IRC_commands#AWAY).

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[Message]] |   Message   |

The message content is extracted from the message struct.

- If the content is empty, the away message is cleared
- If the content is not empty, the away message is set and the server confirms with a chat message from [[BanchoBot]]

When another user sends a private message to someone with an away message set, they automatically receive the away message in response.