MultiChat features a built-in /nick command which is provided in the MultiChatBridge part of the plugin. I.e. it executes on your Spigot server not on bungeecord. Therefore the permission to use this must be assigned using a spigot permissions plugin, not your bungeecord one.

The /nick command allows you to give a player a nickname. For example '/nick Revilo410 Revilo' will make my name in chat display as Revilo instead of Revilo410. To display a nickname use /nick Revilo410 off.

multichatbridge.nick.self : Allows players to nickname themselves
multichatbridge.nick.others : Allows players to nickname anyone, including themselves

The nickname command will be available on sponge as of version 1.4.2, the permissions will be multichatsponge.nick.self and multichatsponge.nick.others, and it will work in exactly the same way as the spigot version.

The /realname command allows a player to find the real name of someone with a nickname. It is currently only avaliable on SPIGOT. permission: 'multichatbridge.realname'