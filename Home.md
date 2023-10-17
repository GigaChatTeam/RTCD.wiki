Welcome to the documentation on the external API of RTCD servers!

All documentation on the development and work with RTCD servers lies in three categories. The first is the commands that the server receives from clients directly during communication. The second is the notification commands that the server receives from external servers. The third is an internal API for working with repositories and/or notifying central servers.

If you wish to contribute to the development, please also supplement the corresponding table.

# Basic commands (incoming)
| Command category  | Full intentions of command | Full description of command | Arguments | Current version and last applied commit |
| :-------------: | :-------------: | ------------- | ------------- | ------------- |
| Administration | `ADMIN-CHANNELS-CREATE` | Creates new channel with selected parameters | `owner` - `INT64`: ID of owner of new channel<br>`title` - `STRING`: title of channel being created | **Not released** |
| Administration | `ADMIN-CHANNELS-USERS-ADD` |  |  | **Not implemented** |
| Administration | `ADMIN-CHANNELS-USERS-REMOVE` |  |  | **Not implemented** |
| Account management | `USER-CHANNELS-JOIN` |  |  | **Not implemented** |
| Account management | `USER-CHANNELS-LEAVE` |  |  | **Not implemented** |
| Communication | `USER-CHANNELS-MESSAGES-POST-NEW` | Sends new text message to the selected channel | `author` - `INT64`: ID of author of message<br>`channel` - `INT64`: ID of target channel<br>`text` - `STRING`: Message text | **Not implemented** |
| Communication | `USER-CHANNELS-MESSAGES-POST-FORWARD-MESSAGE` |  |  | **Not implemented** |
| Communication | `USER-CHANNELS-MESSAGES-POST-FORWARD-POST` |  |  | **Not implemented** |

