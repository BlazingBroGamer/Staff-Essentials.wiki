#Staff Alert#
Alert players online with a simple command!

##Commands##
Command: /sa or /staffalert

Usage: /sa <Message>

Description: Alert every staff member online with the message on the action bar and in the chat!

##Extra##
The configuration section for the Staff Alert allows you to edit a lot of things!

    # Permission for them to receive the broadcast message
    StaffAlertPermission: staffessentials.staff

    # Alert Staff Format
    # Variables 
    # %message% - Message to be sent
    # %player% - Name of Sender
    StaffAlertFormat: '&0[&bStaffAlert&0]&f %message%'

    # Enable this if you want the message to be sent via Action Bar as well
    AlertActionBar: true

    # Action Bar Format - Has to have AlertActionBar on true
    # Variables
    # %message% - Message to be sent
    # %player% - Name of Sender
    ActionBarFormat: '&0[&bStaffAlert&0]&f %message%'