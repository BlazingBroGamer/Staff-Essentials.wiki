#Staff Online#
This plugin will help players see the staff online.

##Commands##
Command: /stafflist or /slist

Usage: /slist

Description: Shows the list of staff online!

##Permissions##
As this command should be usable by every player online, this command does not have a permission to use it. There is a permission, though, to have their name listed in the Staff List which can be edited here:

    # Permission for their name to be displayed in the staffs list
    StaffPermission: staffessentials.staff

##Extra##
You can also edit how the /list looks, with place holders which will be a great help. 

    # The message to send when a player runs the command
    # Variables
    # %staffcount% - Staff online
    # %staff% - List of staff online
    StaffList:
    - '&cStaff Online: %staffcount%'
    - '&bStaff with Name: %staff%'

To add a new line, just click enter and start the line with a '-'.

There is also an option to disable this command like this:

    # If you do not want this, then set this to false
    StaffListEnabled: false