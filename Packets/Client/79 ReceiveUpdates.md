| Size |      Datatype      | Description |
|:----:|:------------------:|:------------|
|  4   | [[PresenceFilter]] | Filter      |

Sets how the client wants to receive presence/stats updates.  
The filter can be:
- **All:** All online players will be sent
- **Friends:** Only online friends will be sent
- **None:** No players will be sent

After setting the filter, the server sends back matching presence bundles with [[96 UserPresenceBundle]].