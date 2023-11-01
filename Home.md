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
|  Command category  |          Full intentions of command           | Full description of command                     | Required arguments                                                                                                                           | Optional arguments                                                                                                                                                                                        | Current version and last applied commit |
|:------------------:|:---------------------------------------------:|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------:|
|   Administration   |            `ADMIN-CHANNELS-CREATE`            | Creates new channel with selected parameters    | `title` - `STRING`: title of channel being created                                                                                           | `description` - `STRING`: description for channel being created<br>`permissions` - `INT64`: users permissions template                                                                                    |            **Not released**             |
|   Administration   |            `ADMIN-CHANNELS-DELETE`            | Deletes specified channel                       | `channel` - `INT64`: ID of channel to delete                                                                                                 | `reason` - `STRING`: reason for channel deletion                                                                                                                                                          |           **Not implemented**           |
|   Administration   |    `ADMIN-CHANNELS-SETTINGS-EXTERNAL-NAME`    | Sets new channel name                           | `channel` - `INT64`: ID of channel to rename<br>`title` - `STRING`: new channel name                                                         |                                                                                                                                                                                                           |           **Not implemented**           |
|   Administration   |          `ADMIN-CHANNELS-USERS-ADD`           | Adds specified user to channel                  | `user` - `INT64`: ID of user to add to channel<br>`channel` - `INT64`: ID of channel to add                                                  |                                                                                                                                                                                                           |           **Not implemented**           |
|   Administration   |         `ADMIN-CHANNELS-USERS-REMOVE`         | Remove specified user from channel              | `user` - `INT64`: ID of user for remove from channel<br>`channel` - `INT64`: ID of channel to remove                                         | `reason` - `STRING`: reason for kick user                                                                                                                                                                 |           **Not implemented**           |
| Account management |             `USER-CHANNELS-JOIN`              |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
| Account management |             `USER-CHANNELS-LEAVE`             |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |       `USER-CHANNELS-MESSAGES-POST-NEW`       | Sends new text message to the selected channel  | `channel` - `INT64`: ID of target channel<br>`text` - `STRING`: message text                                                                 | `attachments` - `INT64`:  ID of files declared for attachment<br>`response` - `[INT64, INT64]`: ID of channel and message in it, that is being answered<br>`alias` - `INT64`: ID of alias to be specified |            **Not released**             |
|   Communication    | `USER-CHANNELS-MESSAGES-POST-FORWARD-MESSAGE` | Forwards specified message to specified channel | `channel` - `INT64`: ID of target channel to send<br>`original` - `[INT64, INT64]`: ID of channel and message in it, that is being forwarded |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |  `USER-CHANNELS-MESSAGES-POST-FORWARD-POST`   |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |         `USER-CHANNELS-MESSAGES-EDIT`         |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |        `USER-CHANNELS-MESSAGES-DELETE`        |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |    `USER-CHANNELS-MESSAGES-REACTIONS-ADD`     |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|   Communication    |   `USER-CHANNELS-MESSAGES-REACTIONS-REMOVE`   |                                                 |                                                                                                                                              |                                                                                                                                                                                                           |           **Not implemented**           |
|       System       |         `SYSTEM-CHANNELS-LISTEN-ADD`          | Add channel to active listening                 | `channel` - `INT64`: target channel for adding listening                                                                                     |                                                                                                                                                                                                           |            **Not released**             |
|       System       |        `SYSTEM-CHANNELS-LISTEN-REMOVE`        | Remove channel from active listening            | `channel` - `INT64`: target channel for remove listening                                                                                     |                                                                                                                                                                                                           |            **Not released**             |

# Basic commands (Outgoing)
| Command category | Full intentions of command | Full description of command | Arguments | Current version and last applied commit |
|:----------------:|:--------------------------:|-----------------------------|-----------|-----------------------------------------|
