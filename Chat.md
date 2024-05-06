The most important piece for bancho would probably be the chat. It has not changed a lot, which isn't surprising because IRC already gave peppy a good idea of how to implement it, I believe.

## Channels

When a client logs into bancho, it will get a list of all available channels it can join. This is done with the [[ChannelAvailable|65-ChannelAvailable]] and [[ChannelAvailableAutojoin|67-ChannelAvailableAutojoin]] packets, followed by a [[ChannelInfoComplete|89-ChannelInfoComplete]] packet.

If the server sends `ChannelAvailableAutojoin` packet (e.g. for `#osu` or `#announce`), it will join this channel automatically, like the name suggests.

When the player has joined `#osu` for the first time, the client will display the "Welcome to Bancho!" text, indicating that the login process was done successfully.

## Joining Channels

The channel-join process is as simple, as the client sending a [[JoinChannel|63-JoinChannel]] packet, and the server either responding with a [[ChannelJoinSuccess|64-ChannelJoinSuccess]] packet, or revoking it using the [[ChannelRevoked|66-ChannelRevoked]] packet.

## Public Messages

Public messages get sent to the server with the [[SendMessage|1-SendMessage]] packet, which the server sends to all players in that channel using the [[SendMessage|7-SendMessage]] packet. Just like typical IRC would do as well.

## Private Messages

The client sends private messages using the [[SendPrivateMessage|25-SendPrivateMessage]] packet. The server then sends it to the target client, with the [[SendMessage|7-SendMessage]] packet.