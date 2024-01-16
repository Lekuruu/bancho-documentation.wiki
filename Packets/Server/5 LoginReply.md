This will contain the id of the user that is logging in.
If the login failed, it contains an error code, that the client can use to give the player more information.

Please read [[this page|Login]] for more information.

| Size | Datatype |      Description      |
|:----:|:--------:|:---------------------:|
|  4   |   sInt   | User ID or Error Code |

Here are the possible error codes:

| Response | First version | Description                                             |
|:--------:|:-------------:|:--------------------------------------------------------|
|    -8    |       ?       | The player needs to verify their device on the website  |
|    -7    |       ?       | The player reset their password                         |
|    -6    |       ?       | The player is using a test build and is not a supporter |
|    -5    |       ?       | A server-side error occurred                            |
|    -4    |       ?       | The account was not yet activated                       |
|    -3    |       ?       | The account was banned                                  |
|    -2    |   b282.test   | Update is needed                                        |
|    -1    |   b282.test   | Username/Password incorrect                             |
| User ID  |               | Player has successfully logged in                       |

> [!IMPORTANT]
> Modern clients can interpret the "-4" error, as being banned


