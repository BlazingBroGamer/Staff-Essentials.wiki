#Maintenance#
This is a simple command that puts your server on maintenance mode.

##Commands##
Command: /maintenance or /m

Usage: /m

Description: This command puts your server on or off maintenance mode

##Permissions##
The permission to use the command: StaffEssentials.Maintenance

The permission to be able to come on the server on maintenance mode:

    # Permission to be able to come on the server when it is on maintenance
    MaintenancePermission: staffessentials.staff

##Extra##
There are options to kick players when maintenance mode turns on, and the message when the server is on maintenance mode. These can be edited here:

    # If you turn this on, it will kick all players without permission when maintenance mode
    # is turned on
    KickPlayers: true

    # Message to send if the server is on maintenance
    MaintenanceMessage: '&bThis server is undergoing maintenance!'