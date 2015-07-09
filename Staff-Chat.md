###Staff Chat###
Staff Chat is a very simple feature to the plugin which allows you to join and leave a private chat which is shown only to those who have the permissions to view it.

##Commands##
Command: /sc or /staffchat
Usage: /sc
Description: Enables/Disables the Staff Chat

##Permissions##
There are 2 permissions to this feature, the permission to join the chat and the permission to view the chat.

Command Permission: StaffEssentials.StaffChat (Not case sensitive!)

Chat View permission can be edited in the Staff Chat part of the configuration system like this:

    # The permission to view the chat message
    ViewPermission: staffchat.view

##Extra##
The Staff Chat has an extra feature to get ranks from other plugins. The format of the player name can be changed at:

    # Format for the player when they are in staff chat
    # Variables
    # %player% - Player Name
    # %message% - Message
    # %rank% - Rank of the player
    ChatPrefix: '&0[&4StaffChat&0]&f %rank%%player%: %message%'

For more information, have a look at the [Staff Ranks](https://github.com/BlazingBroGamer/Staff-Essentials/wiki) wiki!