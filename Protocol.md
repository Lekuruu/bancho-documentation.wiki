As explained in the previous document, the client will nowadays connect over **HTTPS**, under **c.ppy.sh**.
However, in 2008 until late 2013, the clients were connecting over TCP on ports **13380 to 13384**, with basically the same behaviour as today.

The first version of "bancho" as we know it was b282.test, and last version to use the TCP-Bancho, was b20130815 according to changelogs.

If a connection has been established, the client needs to login, before it can interact with the server. After that, the client will only send and receive bancho packets. Learn more about the login process [[here|Login]].

## Packet structure

A bancho packet is serialized in binary with little-endian and is made up of a **header**, containing **packet id** and **packet size**, 
followed by the **packet content**, which depends on the packet id.

## Header

| Size | Datatype | Description  |
|:----:|:--------:|:------------:|
|  2   |  uShort  |   PacketId   |
|  1   | boolean  | Compression  |
|  4   |   uInt   | Content Size |
|  ?   |          |   Content    |

If the compression boolean is true, the content is compressed with gzip.
However, please note that modern clients don't support compression anymore, since HTTP already supports this by default.

### Example

Here is an example for the [[LoginReply|5 LoginReply]] packet encoded in hex:

```
05 00 00 04 00 00 00 64 00 00 00
```

In this case, the *packet id* is **5** and the *packet size* is **4**.
The *content* contains an integer, which represents the user id of the player that is connecting to the server **100**.

## Legacy Header

In version b323 and below, the header looks a bit different:

| Size | Datatype | Description  |
|:----:|:--------:|:------------:|
|  2   |  uShort  |   PacketId   |
|  4   |   uInt   | Content Size |
|      |          |   Content    |

The gzip compression is enabled by default in these versions.
