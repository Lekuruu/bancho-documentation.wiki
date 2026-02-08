Sent when a private message cannot be delivered to the target user.

A message will appear in red text: `<Username> is currently blocking private messages from people not on their friends list!`

| Size |  Datatype   | Description |
|:----:|:-----------:|:-----------:|
|      | [[Message]] |   Message   |

This packet is sent when:
- The target user has [[friend-only DMs|99 ChangeFriendonlyDms]] enabled and the sender is not on their friends list
- The target user has blocked the sender

> [!NOTE]
> I'm not sure if this packet is *actually* sent when the target user is blocked, but it makes sense from my pov.
