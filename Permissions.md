## MultiChat (Proxy) Permissions - Bungeecord, Waterfall etc.

MultiChat requires many permissions to be given to your players in order for them to use the plugin. The majority of MultiChat's permissions are currently for your proxy server. This means they need to be set on Bungeecord, Waterfall Travertine or whatever proxy you currently use. You will likely need a permissions plugin which is compatible with your proxy, for example LuckPermsBungee or BungeePerms.

I've sectioned off the permissions between "player permissions", "staff permissions", and "admin permissions", but you may want to move them around between different ranks to suit your server, this is just my guideline.

### Player Permissions

    multichat.chat.mode (Use /local and /global)
    multichat.chat.link (Use links in chat - If this option is enabled in chatcontrol.yml)
    multichat.chat.channel (Use the basic /channel command)
    multichat.chat.channel.switch (Switch channels with the /channel command)
    multichat.chat.channel.hide (Hide channels)
    multichat.chat.channel.show (Show channels)
    multichat.chat.msg (Use /message and /reply)
    multichat.chat.helpme (Use the /helpme command)
    multichat.chat.clear (Clear player's own chat stream)
    multichat.group (Use all regular /group and /gc commands except creating new groups)
    multichat.group.create (Allows the player to create new group chats)
    multichat.ignore (Ability to use /ignore <player>)

### Staff Permissions

    multichat.staff.list (Use /staff)
    multichat.staff.listgroups (Use /groups)
    multichat.staff.mod (Use /mc and /mcc)
    multichat.staff.spy (Use /group spy <chat> and /group spy all and also /group list <GroupName Even If You Aren't A Member Of The Chat>) (Also allows socialspy use)
    multichat.staff.display (Use /display)
    multichat.chat.color (Use COLOUR CODES IN MAIN CHAT [Can always in /msg, gc etc.])
    multichat.chat.freeze (Use /freezechat)
    multichat.chat.always (Bypass frozen chat)
    multichat.staff (Appear in the /staff list and receive /helpme notifications)
    multichat.staff.silentjoin (Join and quit the network silently, a message will be displayed to anyone else with the permission)
    multichat.chat.clear.all (Clear chat from all servers)
    multichat.chat.clear.global (Clear global chat)
    multichat.chat.clear.server (Clear chat of the current server)
    multichat.announce (Add, remove, list, start and stop announcements)
    multichat.bulletin (Use all bulletin commands)
    multichat.cast.<CAST NAME> (Use the specified cast (custom broadcast))
    multichat.cast.admin (Create, delete, and use any cast (custom broadcast))
    multichat.bypass (Ability to use the /multichatbypass command)
    multichat.mute (Ability to use /mute <player>)
    multichat.mute.bypass (Prevents player from being muted)
    multichat.ignore.bypass (Prevents player from being ignored)
    multichat.spam.bypass (Prevents anti-spam triggering for this player)

### Admin Permissions

    multichat.staff.admin (Use /ac and /acc)
    multichat.admin (Use /multichat and all sub commands including save and reload)
    multichat.staff.spy.bypass (Any conversation involving you will not show up in social spy, EXCEPT ON CONSOLE!)
    multichat.execute (Allows the player to use the multichat execute command)

***

## MultiChatLocal Permissions (To be set on your individual Minecraft servers)

Please note in an update soon, all old "multichatspigot" and "multichatsponge" permissions will be combined to become "multichatlocal"

### SPIGOT

MultiChat features a built-in /nick command which is provided in the MultiChatSpigot part of the plugin. I.e. it executes on your Spigot server not on bungeecord. Therefore the permission to use this must be assigned using a spigot permissions plugin, not your bungeecord one.

The /nick command allows you to give a player a nickname. For example `/nick Revilo410 Revilo` will make my name in chat display as Revilo instead of Revilo410. To disable a nickname use `/nick Revilo410 off`.

The /realname command allows a player to find the real name of someone with a nickname.

_Prior to 1.7 the permission nodes were `multichatbridge`, not `multichatspigot`_

    multichatspigot.nick.self (Ability to set a nickname for yourself)
    multichatspigot.nick.others (Allows player to nickname any players)
    multichatspigot.nick.impersonate (Allows use of the real name of another player as their nickname)
    multichatspigot.nick.special (Ability to use special characters in nicknames (anything other than "^[a-zA-Z0-9&_]+$"))
    multichatspigot.nick.color/colour (Ability to use colour codes in nicknames) (&a &b &1 &2 etc.)
    multichatspigot.nick.format (Ability to use format codes in nicknames) (&l &o etc.)
    multichatspigot.nick.anylength (Allows nickname longer than the max value or shorter than the min value)
    multichatspigot.nick.blacklist (Allows player to use nicknames on the blacklist)
    multichatspigot.realname (Allows player to use the /realname command)
    multichatspigot.realname.partial (Allows partial nicknames to be found for a /realname query)
    multichatspigot.realname.nolimit (Allows ALL matches for a realname query to be shown instead of limit 10)
    multichatspigot.username (Allows player to use the /username command)
    multichatspigot.username.partial (Allows partial names to be found for a /username query)
    multichatspigot.username.nolimit (Allows ALL matches for a username query to be shown instead of limit 10)
    multichatspigot.reload (Reload MultiChatSpigot)
    multichatspigot.pexecute (Allows player to execute proxy commands from local spigot servers)

***

### SPONGE

As of version 1.8, the Sponge nickname command is just as powerful as the Spigot one and commands such as /realname and /username are also now on Sponge!

    multichatsponge.nick.self (Ability to set a nickname for yourself)
    multichatsponge.nick.others (Allows player to nickname any players)
    multichatsponge.nick.impersonate (Allows use of the real name of another player as their nickname)
    multichatsponge.nick.special (Ability to use special characters in nicknames (anything other than "^[a-zA-Z0-9&_]+$"))
    multichatsponge.nick.color/colour (Ability to use colour codes in nicknames) (&a &b &1 &2 etc.)
    multichatsponge.nick.format (Ability to use format codes in nicknames) (&l &o etc.)
    multichatsponge.nick.anylength (Allows nickname longer than the max value or shorter than the min value)
    multichatsponge.nick.blacklist (Allows player to use names on the blacklist)
    multichatsponge.realname (Allows player to use the /realname command)
    multichatsponge.realname.partial (Allows partial nicknames to be found for a /realname query)
    multichatsponge.realname.nolimit (Allows ALL matches for a realname query to be shown instead of limit 10)
    multichatsponge.username (Allows player to use the /username command)
    multichatsponge.username.partial (Allows partial names to be found for a /username query)
    multichatsponge.username.nolimit (Allows ALL matches for a username query to be shown instead of limit 10)
    multichatsponge.pexecute (Allows player to execute proxy commands from local sponge servers)
