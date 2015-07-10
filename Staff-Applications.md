#Staff Applications#
This feature is another big feature of the plugin. This allows your players to apply as staff in game.

##Player Commands##
Command: /app

Usage:
- /app write
- /app end

Description:  
/app write - Start writing an application  
/app end - End and submit the application

##Staff Commands##
Command: /sapp or /staffapplication

Usage:
- /sapp list
- /sapp read [Player]
- /sapp accept [Player]
- /sapp deny [Player]

Description:
/sapp list - List every player that applied
/sapp read [Player] - Read that player's application
/sapp accept [Player] - Accept that player's application
/sapp dent [Player] - Deny that player's application

##Permissions##
The player commands do not require a permission to allow any player to apply for staff (which is what most people would want)

Staff Command Permission: StaffEssentials.StaffApplication

##Extra##
When a player does /app write, they need to start writing into the chat. The plugin will read all of the messages in the chat and send it as an application.