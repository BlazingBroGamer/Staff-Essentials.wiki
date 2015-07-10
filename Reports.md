#Reports#
Reports are one of the most useful features of this plugin. It allows players to report other players for doing something bad.

##Report Command##
Command: /report

Usage: /report [Player] [Reason]

Description: Report a player with that reason


##Staff Report Command##
Main Command: /sr or /staffreport

Usage:
- /sr list
- /sr list [Page]
- /sr close [Player] [ID] 

Description:
/sr list: Get the list of reports
/sr list [Page]: Get the list of reports on that page
/sr close [Player] [ID]: Delete the report with the id of the player

##Extra##
There are a lot of features to edit for the reports, including:
- Report Format
- Report View Permission
- Show on join option
- Report Message on join
- Amount of reports per page

and there are more to come!

    # The format you want the reports to be shown in
    # Variables:
    # %id% - The id of the report
    # %reporter% - The reporter of the report
    # %report% - The reason of the report
    # %reported% - The player that had been reported
    ReportFormat:
    - '&6%id%) Reporter: &c%reporter%'
    - '    &6Report: &c%report%'
    - '    &6Reported: &c%reported%'

    # Permission for them to be sent the message when someone reports
    ReportView: staffessentials.report

    # Turn this to true if you want the staff to see the reports when they join
    ShowOnJoin: true

    # Message to send when the player joins if the above is turned to true
    # Variables:
    # %amount% - Amounts of reports open
    ReportMessage: '&4There are currently &b%amount% &4 reports open!'

    # Put amount of reports per page when you do /report list
    ReportsPerPage: 4