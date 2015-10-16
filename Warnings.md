# Warnings
Warnings are a simple way of giving players warn points with a simple command.

# Commands
Command: /warn

Usage: /warn [Player] [RuleName]

Description: Warn a player with a certain rule

# Permissions
Command Permission: staffessentials.warn (Not case sensitive)

# Extra
There are a few things you need to configure to make this all work.

    # Warnings
    # Format:
    # Rule Name:
    #     Message: "Message Here"
    #     WarnAmount: Amount of warnings the player gets
    Warnings:
        Rule1:
            Message: "No XRay"
            WarnAmount: 3
        Rule2:
            Message: "No Fly Hack"
            WarnAmount: 2

    # Punishments
    # WarnAmount:
    # - 'Command 1'
    # - 'Command 2'
    # - 'Command 3' (And so on)
    Punishments:
        5:
        - 'tempban %player% 1m'
        - 'bc %player% has been temp banned for 1 minute!'
        10:
        - 'ban %player%'
        - 'bc %player% has been banned!'

    # Amount of time for a warning amount to be removed from a player (in seconds)
    WarningRemoveTime: 50