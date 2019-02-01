## Bungeecord Permissions

MultiChat requires many BungeeCord permissions to be given to your players in order for them to use the plugin. This lets you have absolute control over what they can and cannot do.

I've sectioned off the permissions between "player permissions", "staff permissions", and "admin permissions", but you may want to move them around between different ranks to suit your server, this is just my guideline.

### Player Permissions

    multichat.chat.mode (Use /local and /global)
    multichat.chat.msg (Use /message and /reply)
    multichat.group (Use all regular /group and /gc commands except creating new groups)
    multichat.group.create (Allows the player to create new group chats)
    multichat.chat.helpme (Use the /helpme command)
    multichat.chat.clear (Clear player's own chat stream)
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
    multichat.chat.clear.all
    multichat.chat.clear.global
    multichat.chat.clear.server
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

***

## Spigot Permissions (For MultiChatBridge)

    multichatbridge.nick.format (Ability to use format codes in nicknames)
    multichatbridge.nick.anylength (Allows nickname longer than 20 characters)

***

## Sponge Permissions (For MultiChatSponge)


