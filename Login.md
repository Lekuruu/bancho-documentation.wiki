When the client has established a connection to the server, it will send the following information separated by "\\r\\n":

|    Name     | Description                           |
|:-----------:|:--------------------------------------|
|  Username   | The username of the player            |
|  Password   | The md5 hash of the player's password |
| Client Info | See below                             |

The server will then respond with a [[LoginReply|5 LoginReply]] packet, containing either the player id or an error:

| Response | Description                                             |
|:--------:|:--------------------------------------------------------|
|    -8    | The player needs to verify their device on the website  |
|    -7    | The player reset their password                         |
|    -6    | The player is using a test build and is not a supporter |
|    -5    | A server-side error occurred                            |
|    -4    | The account was not yet activated                       |
|    -3    | The account was banned                                  |
|    -2    | Update is needed                                        |
|    -1    | Username/Password incorrect                             |
|  UserId  | Player has successfully logged in                       |

### After Login

The server will send some additional packets after the login was successful.
*See [[After Login]]*.

### Differences from TCP to HTTP

The HTTP client always includes a special `osu-token` header with each request. If this header is missing, it means the client wants to log in. The server can specify this header by setting the `cho-token` header to a value on the login response, which the client will then use for all future requests. This process allows the server to recognize and identify each client for every request it makes.

## Client Info

The client info is separated by "|" and contains the following information:

|         Name          | Description                         |
|:---------------------:|:------------------------------------|
|      Build Name       | The client version (e.g. b20130303) |
|      UTC Offset       | The UTC offset of the Device        |
| Display City Location | Either 1 or 0 (True/False)          |
|      Client Hash      | See below                           |
|    Friendonly DMs     | Either 1 or 0 (True/False)          |

## Client Hash

The client hash is separated by ":" and contains the following information:

|          Name           | Description                                |
|:-----------------------:|:-------------------------------------------|
|  Executable Name Hash   | MD5 hash of the executable name (osu!.exe) |
|   Network Interfaces    | See below                                  |
| Network Interfaces Hash | MD5 hash of all physical addresses         |
|        UniqueId         | See below                                  |
|        UniqueId         | See below                                  |

### Network Interfaces

The network interface is a string of all [physical addresses](https://learn.microsoft.com/en-us/windows/win32/network-interfaces#network-interface-identifiers-and-properties) seperated by dots.
If a client is running under wine, then the string will just contain "runningunderwine".

### Unique IDs

Unique ids are used to identify new devices and inform the player about them.

The **first one** is an md5 hashed **registry key** ("Software\\osu!\\UninstallID"), that is randomly generated when you first open the game.

The **second one** is an md5 hash of your disk drive signature.

### Display City Location

Clients around b1700 and lower had the option to display the city name of the user, which is unused nowadays.
