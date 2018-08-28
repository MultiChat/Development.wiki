In version 1.3.1 of MultiChat network join and quit messages were added. This means whenever someone joins your bungeecord network a message will be displayed, and when someone quits the bungeecord network another messages is displayed. These can be configured and enabled/disabled in the "joinmessages.yml" config file. This can be found in the standard MultiChat plugin folder.

You can allow staff to join the network silently without players seeing a message by granting the staff member the `multichat.staff.silentjoin` permission. Other staff with the same permission will see a message saying the staff member has silently joined the network.

The options in the joinmessages.yml file are as follows:

`showjoin: true`

This determines if join messages are displayed for the network. If this is false then no join messages will be displayed.

`showquit: true`

This determines if quit messages are displayed for the network. If this is false then no quit messages will be displayed.

`serverjoin: "&e%NAME% &ejoined the network"`

The message shown when a player joins your bungeecord network. Supports the standard MC colour codes and %NAME% for the player's name.

`silentjoin: "&b&o%NAME% &b&ojoined the network silently"`

The message shown to any staff members with the silent join permission when another staff member with the silent join permission joins the network.

The following are the same as above but for the network quit messages instead of joining:

    #NETWORK quit message

    networkquit: "&e%NAME% left the network"

    #NETWORK SILENT quit message

    silentquit: "&b&o%NAME% &b&oleft the network silently"
