## Player Information

Getting player information from bancho has changed a lot over the years. Because of the increasing number of players, peppy needed so make a lot of adjustments to ensure that the server can actually handle the large userbase.

Today the player information is split up in the [[UserPresence]] and the [[UserStats]]. But sending both of them for all 10k players online would be a huge bottleneck to bancho, so thats why the [[UserPresenceSingle|95-UserPresenceSingle]] and [[UserPresenceBundle|96-UserPresenceBundle]] packets got introduced in 2012, which are just sending the user ids to the client, so that it can request the user information when needed.

The client will automatically request player information when pressing F9 in-game, using the [[PresenceRequest|97-PresenceRequest]] packet. After it has received the precense of each player, it will sort all players by rank and then request the stats of the visible player-cards with the [[StatsRequest|85-StatsRequest]] packet.

## Player Status

The client can both request and update their status using the [[RequestStatus|3-RequestStatus]] and [[ChangeStatus|0-ChangeStatus]] packets respectively. The user status will be included in the [[UserStats]].

## Friends

When the client logs in, the server will send the current friends list with the [[FriendsList|72-FriendsList]] packet. It can then send the [[AddFriend|73-AddFriend]] and [[RemoveFriend|74-RemoveFriend]] packets, to add/remove friends.