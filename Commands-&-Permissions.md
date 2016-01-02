# Permissions
* Optional variable  - \<variable\>
* Mandatory variable - [variable]

## Command Permissions
| Commands                               | Permissions                                                                                   | Description                                                        |
|----------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| /mute [Player]                         | staffessentials.mute                                                                          | Mutes a player                                                     |
| /unmute [Player]                       | staffessentials.mute                                                                          | Unmute a player                                                    |
| /tempmute [Player] [Minutes] [Reason]  | staffessentials.tempmute                                                                      | Temporarily mutes a player                                         |
| /ban [Player] [Reason]                 | staffessentials.ban                                                                           | Ban a player                                                       |
| /tempban [Player] [Minutes] [Reason]   | staffessentials.tempban                                                                       | Temporarily ban a player                                           |
| /unban [Player]                        | staffessentials.unban                                                                         | Unban a player                                                     |
| /cc \<player\>                           | staffessentials.clearchat.all (Everyone)  staffessentials.clearchat.player (Single Player) | Clear chat                                                         |
| /sl                                    | staffessentials.stafflog                                                                      | Read logs of certain commands                                      |
| /fr \<player\>                           | staffessentials.freeze                                                                        | Freeze single/all players except those with staffessentials.bypass |
| /uf \<player\>                           | staffessentials.unfreeze                                                                      | Unfreeze single/all players                                        |
| /invcheck [player]                     | staffessentials.inventorycheck                                                                | Checks a player inventories'                                       |
| /m                                     | staffessentials.maintenance                                                                   | Trigger maintenance                                                |
| /report [player] [reason]              | None!                                                                                         | Reporting a player (by a player)                                   |
| /sr [list/close]                       | staffessentials.staff                                                                         | Reading/Closing a player's report                                  |
| /sj                                    | staffessentials.silentjoin                                                                    | Staff silentjoin of server                                         |
| /sa [message]                          | None!                                                                                         | Alerting all staff members with staffessentials.staff perms        |
| /app [write/end]                       | None!                                                                                         | Write a staff application                                          |
| /sapp [list/read/accept/deny] \<player\> | staffessentials.staffapplication                                                              | List/Read/Accept/Deny the staff applications                       |
| /sc                                    | staffessentials.staffchat                                                                     | Open staff chat                                                    |
| /sv                                    | staffessentials.staffvanish                                                                   | Use staff vanish                                                   |
| /warn [player] [rule]                  | staffessentials.warn                                                                          | Warns a player                                                     |

## Other Permissions
| Permissons                  | Description                                                                                            |
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| staffessentials.log         | Logs a player's commands as configured in the settings                                                 |
| staffessentials.bypass      | Bypass the freeze command                                                                              |
| staffessentials.staff       | - Be alerted by staff alert  - Listed under staff list  - Allowed to enter server under maintenance mode |
| staffessentials.joinmessage | Announce to the whole server upon joining. (Not needed in many conditions)                             |
| staffessentials.view        | Able to read the staff chats                                                                           |