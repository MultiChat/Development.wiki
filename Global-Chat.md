If you enable global chat in your config file then it means that all the servers connected to your bungeecord network can communicate with the same chat stream. You can also exclude any number of servers from this using the config file. (This means they will use the default chat managed by the spigot server and whatever plugins you have installed there)

**Please see the configuration section for information about fetching display names from spigot servers etc.**

***

## Chat Mode

_MultiChat uses the following commands to differentiate between local and global chat. This is an OUTDATED feature which isn't very useful! In future versions this method of handling the chat will be replaced with something much better._

There are 2 commands associated with local and global chat:

**`/local`**

and 

**`/global`**

By default all players will be in "global mode", meaning that they will see the messages from all servers connected to the global chat. If a server is exempt from the global chat in the config file they will not see that server's messages. 

If a player uses /local to go into local chat mode, they will only see messages from the server they are currently on. Additionally, only players on the same server as them will be able to see their messages. This is regardless of if the other player is in global mode or not. Here are some examples:

**PlayerOne:** LOBBY: LOCAL MODE: Hello!  
**PlayerTwo:** LOBBY2: LOCAL MODE: I CANNOT SEE ANYTHING

**PlayerOne:** LOBBY: LOCAL MODE: Hello!  
**PlayerTwo:** LOBBY2: GLOBAL MODE: I CANNOT SEE ANYTHING

**PlayerOne:** LOBBY: LOCAL MODE: Hello!  
**PlayerTwo:** LOBBY: LOCAL MODE: Hey there, I see your message!

**PlayerOne:** LOBBY: LOCAL MODE: Hello!  
**PlayerTwo:** LOBBY: GLOBAL MODE: Hey there, I see your message!

**PlayerOne:** LOBBY: GLOBAL MODE: Hello!  
**PlayerTwo:** LOBBY: LOCAL MODE: Hey there, I see your message!

Permission: `multichat.chat.mode`

***

To use the minecraft formatting codes in GLOBAL chat, players will need:

`multichat.chat.color`

Staff can freeze the chat with /freezechat to stop all messages from being sent. The permission for this is:

`multichat.chat.freeze`

and this can be bypassed to allow specific players to speak while chat is frozen with:

`multichat.chat.always`

There are also commands avaliable for clearing the chat stream.

`/clearchat [self/server/global/all]`

`multichat.chat.clear`

(Ability to clear own chat stream)

`multichat.chat.clear.all`

(Ability to clear ALL chat from every server and player on the network)

`multichat.chat.clear.server`

(Ability to clear chat from the specific server you are connected to)

`multichat.chat.clear.global`

(Ability to clear chat from all servers connected to the global chat stream)

After the global chat section is the complete opposite, the [private messaging](https://github.com/MultiChat/Development/wiki/Private-Messaging) section. You should take a look at that now.