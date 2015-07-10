#Clear Chat#
This plugin allows you to clear player's chat, and the chat of everyone on the server!

##Commands##
Command: /cc or /clearchat

Usage: /cc
       /cc <Player>

Description: /cc clears the chat of every player on the server, and /cc <Player> clears the chat of every player on the server.

##Permissions##
Permissions: StaffEssentials.ClearChat.All and StaffEssentials.ClearChat.Player (Not case sensitive!)


##Extra##
You can edit the message to send and how many lines to clear in the config!

    # ---------- [Clear Chat] ----------
    # This configuration section is for Clear Chat

    # Lines to clear when a player does /cc or /clearchat
    LinesToClear: 100

    # Message to send when a player's chat is cleared
    # Variables
    # %player% - The player who cleard the chat
    ClearedMessage: '&bChat has been &acleared &b by: &c%player%'