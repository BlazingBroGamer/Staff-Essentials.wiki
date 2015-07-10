#Command Logs#
This feature will log every command a staff or player uses.

##Commands##
Main Command: /sl or /stafflog

Usage:
- /sl [Player]
- /sl clear [Player]

Description:
/sl [Player: Gets the commands that the player runs
/sl clear [Player]: Clears that player's command log

##Permissions##
Permission: StaffEssentials.StaffLog (Not case sensitive!)

##Extra##
To have the commands logged, the player needs to have the permission which can be edited here:

    # Permission needed for the player's commands to be logged
    # (Leave it blank for all players)
    LogPermission: staffessentials.log

Commands to log can be edited here:

    # Commands to log
    LogCommands:
    - op
    - home

###Explanation of Commands to Log###
The commands to log will be determined by what they start with. So for example, if the LogCommands has 'msg' in one of them, the command /msg <Player> and /msg <Player> <Message> will both be logged.

To add a new command to log, click enter then start the line of with a '-'.