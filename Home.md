Welcome to the documentation on the external API of RTCD servers!

All documentation on the development and work with RTCD servers lies in three categories. The first is the commands that the server receives from clients directly during communication. The second is the notification commands that the server receives from external servers. The third is an internal API for working with repositories and/or notifying central servers.

If you wish to contribute to the development, please also supplement the corresponding table.

# Start

Entry point

* WS `ws://<?>/`

Arguments

* `id`: int64 - user ID to log in
* `token`: str - token for user authorization

Result

Was the authorization completed?
* TRUE
* * The connection will be established, you will be notified.
* FALSE
* * The connection will be closed with code `406`

Common commands template

**\<COMMAND\>%\<CONTROLHASH\>%\<DATA\>**

* COMMAND - string of upper latin letters and the `-` signs, which are the separator of the identification of the team categories. Examples:
* * `CHANNELS-USE-MESSAGES-POST-NEW`
* * `CHANNELS-ADMIN-USERS-ADD`
* * `CHANNELS-USE-MESSAGES-ATTACHMENTS-REORGANIZE`
* CONTROLHASH - an arbitrary string to be indexed by the client that sent it. It is recommended to use a hash-code from DATA
* DATA - string in JSON format containing the command arguments

# Basic commands (incoming)
|  Command category  |          Full intentions of command           | Full description of command                    | Arguments                                                                                                                   | Current version and last applied commit |
|:------------------:|:---------------------------------------------:|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|:---------------------------------------:|
|   Administration   |            `ADMIN-CHANNELS-CREATE`            | Creates new channel with selected parameters   | `owner` - `INT64`: ID of owner of new channel<br>`title` - `STRING`: title of channel being created                         |            **Not released**             |
|   Administration   |          `ADMIN-CHANNELS-USERS-ADD`           |                                                |                                                                                                                             |           **Not implemented**           |
|   Administration   |         `ADMIN-CHANNELS-USERS-REMOVE`         |                                                |                                                                                                                             |           **Not implemented**           |
| Account management |             `USER-CHANNELS-JOIN`              |                                                |                                                                                                                             |           **Not implemented**           |
| Account management |             `USER-CHANNELS-LEAVE`             |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |       `USER-CHANNELS-MESSAGES-POST-NEW`       | Sends new text message to the selected channel | `author` - `INT64`: ID of author of message<br>`channel` - `INT64`: ID of target channel<br>`text` - `STRING`: Message text |            **Not released**             |
|   Communication    | `USER-CHANNELS-MESSAGES-POST-FORWARD-MESSAGE` |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |  `USER-CHANNELS-MESSAGES-POST-FORWARD-POST`   |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |         `USER-CHANNELS-MESSAGES-EDIT`         |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |        `USER-CHANNELS-MESSAGES-DELETE`        |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |    `USER-CHANNELS-MESSAGES-REACTIONS-ADD`     |                                                |                                                                                                                             |           **Not implemented**           |
|   Communication    |   `USER-CHANNELS-MESSAGES-REACTIONS-REMOVE`   |                                                |                                                                                                                             |           **Not implemented**           |
|       System       |         `SYSTEM-CHANNELS-LISTEN-ADD`          | Add channel to active listening                | `client` - `INT64`: ID of client to add listening to channel<br>`channel` - `INT64`: Target channel for adding listening    |            **Not released**             |
|       System       |        `SYSTEM-CHANNELS-LISTEN-REMOVE`        |                                                |                                                                                                                             |           **Not implemented**           |

# Basic commands (Outcoming)
| Command category | Full intentions of command | Full description of command | Arguments | Current version and last applied commit |
|:----------------:|:--------------------------:|-----------------------------|-----------|-----------------------------------------|
