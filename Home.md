Welcome to the documentation on the external API of RTCD servers!

All documentation on the development and work with RTCD servers lies in three categories. The first is the commands that the server receives from clients directly during communication. The second is the notification commands that the server receives from external servers. The third is an internal API for working with repositories and/or notifying central servers.

If you wish to contribute to the development, please also supplement the corresponding table.

# Basic commands (incoming)
| Command category  | Full intentions of command | Full description of command | Arguments | Current version and last applied commit |
| :-------------: | :-------------: | ------------- | ------------- | ------------- |
| Administration | `ADMIN-CHANNELS-CREATE` | Creates a new channel with current parameters | `owner` - `INT64`: ID of owner of new channel<br>`title` - `STRING`: title of channel being created | **Not released** |
| Administration | `ADMIN-CHANNELS-USERS-ADD` | Content Cell | Content Cell | **Not implemented** |
| Administration | `ADMIN-CHANNELS-USERS-REMOVE` | Content Cell | Content Cell | **Not implemented** |
| Administration | `USER-CHANNELS-JOIN` | Content Cell | Content Cell | **Not implemented** |
| Administration | `USER-CHANNELS-JOIN` | Content Cell | Content Cell | **Not implemented** |
| Administration | `USER-CHANNELS-JOIN` | Content Cell | Content Cell | **Not implemented** |
| Administration | `USER-CHANNELS-JOIN` | Content Cell | Content Cell | **Not implemented** |
