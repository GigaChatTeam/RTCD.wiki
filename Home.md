Welcome to the documentation on the external API of RTCD servers!

All documentation on the development and work with RTCD servers lies in three categories. The first is the commands that
the server receives from clients directly during communication. The second is the notification commands that the server
receives from external servers. The third is an internal API for working with repositories and/or notifying central
servers.

If you wish to contribute to the development, please also supplement the corresponding table.

# Start

## Entry point

* WebSockets -> `ws://<?>?<KEY 1>=<VALUE 1>&<KEY 2>=<VALUE 2>&<...>`

Parameters

* `id`: `INT64` - user ID to log in
* `token`: `STRING` - token for user authorization

## Status statuses

| Status | Reason                                                                                      | Reaction                                                                   |
|:------:|:--------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------|
|  1000  | Forced shutdown command was received from client                                            | -                                                                          |
|  1001  | Client agent terminates connection forcibly<br>Server is shutting down                      | -<br>Request CC server reason for failure and alternative connection point |
|  1400  | User agent has created incorrect connection string                                          | Check client application version and server compatibility version          |
|  1403  | Client specified incorrect data in header when connecting to server                         | Request user's identification data                                         |
|  1406  | Client connection string was compiled correctly, but parameters passed to it are not enough | Check client application version and server compatibility version          |

## Common commands template

**\<COMMAND CODE\>%\<CONTROL HASH\>%\<DATA\>**

* COMMAND CODE - ASCII character string identifying task that command is going to perform
* CONTROL HASH - certain set of characters by which client who sent command should be able to recognize response
* DATA - command parameters in form of JSON-string

## Basic commands (incoming)

| Command category | Target of command | Full intentions of command | HEX-code of intentions | Description                                             | Required arguments                                                              | Optional arguments                                                                                                                                                                                                                                                                                                                                      | Current version and last applied commit |
|:----------------:|:-----------------:|:--------------------------:|:----------------------:|---------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
|  Administration  |     Channels      |        1-011-00-1-1        |           B3           | Creates new channel with selected parameters            | `title` - `STRING`: title of channel being created                              | `description` - `STRING`: description for channel being created                                                                                                                                                                                                                                                                                         | <center>**Not released**                |
|  Administration  |     Channels      |        1-011-00-1-0        |           B2           | Deletes specified channel                               | `channel` - `INT64`: ID of channel to delete                                    | `reason` - `STRING`: reason for channel deletion                                                                                                                                                                                                                                                                                                        | <center>**Not implemented**             |
|  Administration  |     Channels      |       1-011-01-00-01       |          2D1           | Changes external channel settings                       | `key` - `STRING`: what value should be changed<br>`value` - `STRING`: new value | <center>-                                                                                                                                                                                                                                                                                                                                               | <center>**Not implemented**             |
|      System      |     Channels      |                            |           B1           | Requests server to add channel to active listening      | `channel` - `INT64`: ID of channel to add to active listening                   | <center>-                                                                                                                                                                                                                                                                                                                                               | <center>**Not released**                |
|      System      |     Channels      |                            |           B0           | Requests server to remove channel from active listening | `channel` - `INT64`: ID of channel to remove from active listening              | <center>-                                                                                                                                                                                                                                                                                                                                               | <center>**Not released**                |
|       User       |     Channels      |                            |          5CF           | Creates new message in channels                         | `channel` - `INT64`: ID of channel to create new message in channel             | `type` - `STRING`: type for channel for send message<br>`alias` - `UUID`: displays a message on behalf of the user<br>`text` - `STRING`: message type<br>`answer` - `TIMESTAMP`: ID of message to which response is being sent<br>`media` - `INT64[][]`: attaching files to message in form of media<br>`files` - `INT64[]`: attaching files to message | <center>**Not released**                |
|                  |                   |                            |                        |                                                         |                                                                                 |                                                                                                                                                                                                                                                                                                                                                         |                                         |

# Basic commands (Outgoing)

| Command category | Target of command | Full intentions of command | HEX-code of intentions | Description                                                                                    | Arguments | Current version and last applied commit |
|:----------------:|:-----------------:|:--------------------------:|:----------------------:|------------------------------------------------------------------------------------------------|-----------|-----------------------------------------|
|      System      |    Connection     |        1-000-00-00         |           80           | Notifies of connection status change                                                           | <center>- | <center>**Not implemented**             |
|      System      |   Client errors   |        1-000-01-000        |          108           | Notifies client of incorrect intentions are indicated in command                               | <center>- | <center>**Not implemented**             |
|      System      |   Client errors   |        1-000-01-001        |          109           | The server recognized the intents, but client specified incorrect data in command parameters   | <center>- | <center>**Not implemented**             |
|      System      |   Client errors   |        1-000-01-010        |          10A           | Notification when client tries to access prohibited data                                       | <center>- | <center>**Not implemented**             |
|      System      |   Client errors   |        1-000-01-011        |          10B           | Notifies client when he tried to access any data without having appropriate permissions        | <center>- | <center>**Not implemented**             |
|      System      |   Server errors   |        1-000-10-00         |           88           | Server recognized and tried to process command, but it does not have appropriate functionality | <center>- | <center>**Not implemented**             |
|      System      |   Server errors   |        1-000-10-01         |           89           | Internal server error                                                                          | <center>- | <center>**Not implemented**             |
|  Administration  |     Channels      |        1-011-00-1-0        |           B2           | Specified channel has been deleted                                                             | <center>- | <center>**Not implemented**             |
|  Communication   |     Channels      |    1-011-01-00-00-1-11     |          1687          |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |    1-011-01-00-00-1-10     |          1686          |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |    1-011-01-00-00-1-01     |          1685          |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |    1-011-01-00-00-1-00     |          1684          |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |     1-011-01-00-00-0-1     |          B41           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |     1-011-01-00-00-0-0     |          B40           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |       1-011-01-00-01       |          2D1           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |       1-011-01-01-00       |          2D4           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |       1-011-01-01-01       |          2D5           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |       1-011-01-01-10       |          2D6           |                                                                                                |           | <center>**Not implemented**             |
|  Communication   |     Channels      |       1-011-01-01-11       |          2D7           |                                                                                                |           | <center>**Not implemented**             |
