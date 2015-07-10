#Freeze/Unfreeze#
This is yet another simple feature to stop all movements on the server.

##Freeze Commands##
Command: /freeze or /fr

Usage:
- /fr
- /fr [Player]

Description:  
/fr: Freeze every player on the server  
/fr [Player]: Freeze that player

##Freeze Permissions##
Permission to use command: StaffEssentials.Freeze (Not case sensitive!)

##Freeze Extras##
There is a bypass permission to stop getting frozen by another player, which can be edited in the config here:

    # Bypass Permission
    FrozenBypass: staffessentials.bypass

You can change the message being sent when the player gets frozen as well here:


    # Message to send when frozen
    FrozenMessage: '&cYou just got frozen!'

##Unfreeze Commands##
Command: /unfreeze or /uf

Usage:
- /uf
- /uf [Player]

Description:  
/uf: Freeze every player on the server  
/uf [Player]: Freeze that player

##Unfreeze Permissions##
Permission to use command: StaffEssentials.Unfreeze (Not case sensitive!)

##Unfreeze Extras##
You can change the message when a player gets unfrozen here:

    # Message to send when unfrozen
    UnfrozenMessage: '&bThe ice has melted!'

The unfrozen message will not show if the player is already unfrozen.