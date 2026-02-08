This packet does not contain any data.

Sent from the client after it received a [[8 Ping]] packet. The server updates the client's last activity timestamp to track connection health and detect timeouts.

> [!NOTE]
> This packet is only relevant for TCP bancho connections.
> HTTP has no use for it, really.

<!-- TODO: Further explain differences from tcp to http clients -->