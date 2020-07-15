```yaml
############################################################
# +------------------------------------------------------+ #
# |                      MultiChat                       | #
# +------------------------------------------------------+ #
############################################################

# By Revilo410

##################
#   DON'T EDIT   #
version: "1.9.3" #
##################
```
This is the current version of the config file. DO NOT TOUCH IT. This is used to make sure the plugin will not break when updating by using an invalid version of the config file.

***

```yaml
# 1. General
# 2. Private Messaging
# 3. Global Chat
# 4. Group Chats
# 5. Staff Chats
# 6. Other

############################################################
# +------------------------------------------------------+ #
# |                       General                        | #
# +------------------------------------------------------+ #
############################################################

# Should MultiChat fetch the display names from players respective spigot servers rather than those set on bungeecord to use in the global chat?
# Set this to true if you want to use display names set by plugins such as Essentials, Vault etc.
# If you want to use display names set by a bungeecord plugin such as BungeePerms then set this to false.
# PLEASE NOTE THAT IF THIS IS SET TO TRUE, CHAT WILL ONLY WORK IF YOU ALSO PUT THE MULTICHAT.JAR IN THE SPIGOT SERVERS PLUGIN FOLDERS AS WELL
# AS IN THE BUNGEECORD PLUGINS FOLDER!
fetch_spigot_display_names: true
```
This option determines if MultiChat should fetch information like prefixes, suffixes and nicknames from your local spigot/bukkit/sponge servers. If you use plugins like LuckPerms, PEX, GroupManager or anything that uses Vault, then this must be set to true for your prefixes to work! If you don't use any plugin on your local servers, and are one of the people that manages prefixes through some bungeecord plugin (which is very very unusual!), then you should set this instead to false.

***

```yaml
# Should MultiChat set the display name of users to be used in things like the tab list and /glist?
set_display_name: true
```
If this option is set to true, then MultiChat will set the display name of users on both BungeeCord and spigot. This means that the MultiChat display name can be used in tab lists, /glist, and many other places! If you don't want MultiChat to be in charge of setting display names because you have another plugin to do so, then just set this option to false.

***

```yaml
# Display name format
# You can use %NAME% %NICK% %PREFIX% %SUFFIX%
display_name_format: "%PREFIX%%NICK%%SUFFIX%"
```
This is the format that MultiChat uses to set the display name if the above config option is set to true. This allows you to customise what details show up in the tab list etc. For example, if you didnt want the display name shown in tab lists to show the players prefix, just their nickname, then you can set the display name format to '%NICK%'.

***

```yaml
############################################################
# +------------------------------------------------------+ #
# |                  Private Messaging                   | #
# +------------------------------------------------------+ #
############################################################

#############
# PM MODULE #
#############

# Use private messaging?
pm: true
```
Should the MultiChat private messaging system be enabled? If you don't want to use global /msg commands and have another plugin dealing with this, then just set the option to false.

***

```yaml

# Servers to exclude from private messaging
# List like:
# no_pm:
# - Server1
# - Server2
# etc.

no_pm: []
```
If you want some servers to not have access to the private messaging system, then list them here!

***

```yaml
# Allow players to toggle PMs by just typing /msg <playername>
toggle_pm: true
```
Use this setting to enable/disable the private messaging toggle feature. This causes an issue with some muting plugins where players are still able to communicate when muted.

***

```yaml
##############
# PM FORMATS #
##############

# USES STANDARD MINECRAFT '&X' COLOUR/FORMAT CODES
# %MESSAGE% = The sent message
# %NAME% = The name of the sender
# %NAMET% = The name of the target player
# %DISPLAYNAME% = The display name of the sender
# %DISPLAYNAMET% = The display name of the target player
# %PREFIX% = The prefix of the sender
# %PREFIXT% = The prefix of the target
# %SUFFIX% = The suffix of the sender
# %SUFFIXT% = The suffix of the target
# %NICK% = The nickname of the sender
# %NICKT% = The nickname of the target
# %SERVER% = The server of the sender
# %SERVERT% = The server of the target player
# %WORLD% = The world of the sender
# %WORLDT% = The world of the target player

# Sending PM Format

pmout: "&6[&cYou &6-> &c%DISPLAYNAMET%&6] &f%MESSAGE%"
```
This is the message displayed to someone when they send a private message

***

```yaml

# Receving PM Format

pmin: "&6[&c%DISPLAYNAME% &6-> &cMe&6] &f%MESSAGE%"
```
This is the message displayed to someone when they receive a private message

***

```yaml

# SocialSpy Format

pmspy: "&8&l<< &f%NAME% &7-> &f%NAMET%&8: &7%MESSAGE% &8&l>>"
```
This is the message displayed to anyone with social spy enabled when a private message is sent.

***

```yaml

##############
# PM ALIASES #
##############

# The /msg command has the following aliases (other than /msg)
msgcommand:
- m
- message
- t
- tell
- w
- whisper
- chat
- pm

# The /r command has the following aliases (other than /r)
rcommand:
- reply
- respond

# The /socialspy command has the following aliases (other than /socialspy)
socialspycommand:
- spy
- sspy
```
This section allows you to set command aliases for the messaging commands. This is useful if there are conflicts between command names on your server.

***

```yaml
############################################################
# +------------------------------------------------------+ #
# |                    Chat Channels                     | #
# +------------------------------------------------------+ #
############################################################

# The default chat channel that players will be assigned when they first join
# Must be "local" or "global", if anything else is specified then will default to "global"
default_channel: "global"
```
This is the default channel that players will have selected when they join the server. Currently the only options are "local" or "global". If local chat is selected then players messages will by default go to only those on the same server, if global chat is selected then their messages will be seen by everyone on the network.

***

```yaml

# Force players into default channel when they join the server?
force_channel_on_join: false
```
If this setting is true, then players will automatically be set to the default channel every time they join the server. Otherwise the channel they select will be remembered between sessions.

***

```yaml

# The /channel command has the following aliases (other than /channel)
channelcommand:
- ch

# The /global command has the following aliases (other than /global)
globalcommand:
- g

# The /local command has the following aliases (other than /local)
localcommand:
- l
```
This allows you to define aliases for the channel, local and global commands.

***

```yaml

############################################################
# +------------------------------------------------------+ #
# |                     Global Chat                      | #
# +------------------------------------------------------+ #
############################################################

######################
# Global Chat Module #
######################

# Use global public chat?
global: true
```
Should global chat be used on your servers? This makes chat messages synced across your network.

***

```yaml

# Servers to exclude from global chat
# List like:
# no_global:
# - Server1
# - Server2
# etc.

no_global: []
```
Servers listed here will not be a part of the global chat

***

```yaml

#######################
# Global Chat Formats #
#######################

# USES STANDARD MINECRAFT '&X' COLOUR/FORMAT CODES
# %NAME% = The name of the sender
# %DISPLAYNAME% = The display name of the sender
# %PREFIX% = The prefix of the sender
# %SUFFIX% = The suffix of the sender
# %NICK% = The nickname of the sender
# %SERVER% = The server of the sender
# %WORLD% = The world of the sender

# Global Chat Format
# Will display as [FORMAT] [MESSAGE]

globalformat: "&f%DISPLAYNAME%&f: "
```
Allows you to set the chat format for global chat. This is how player's messages will be displayed.

***

```yaml

############################################################
# +------------------------------------------------------+ #
# |                     Group Chats                      | #
# +------------------------------------------------------+ #
############################################################

######################
# Group Chat Formats #
######################

# USES STANDARD MINECRAFT '&X' COLOUR/FORMAT CODES
# %NAME% = The name of the sender
# %MESSAGE% = The sent message
# %CC% = The chat color set by players
# %NC% = The name color set by players
# %GROUPNAME% = Name of the group chat

groupchat:
    format: "%CC%(%NC%%GROUPNAME%%CC%)(%NC%%NAME%%CC%) %MESSAGE%"
    ccdefault: "a"
    ncdefault: "f"
```
This section lets you control the format of the group chats in game. There are two customisable colours that can be set for a group chat. The CHAT COLOUR, and the NAME COLOUR. Players can control these in game using the /group color command. %CC% represents the colour code they have chosen for chat colour, and %NC% represents the colour code set for name colour. `ccdefault` is the default chat colour, and `ncdefault` is the default name colour. These settings use the standard Minecraft colour codes.

***

```yaml

############################################################
# +------------------------------------------------------+ #
# |                     Staff Chats                      | #
# +------------------------------------------------------+ #
############################################################

######################
# Staff Chat Formats #
######################

# USES STANDARD MINECRAFT '&X' COLOUR/FORMAT CODES
# %NAME% = The name of the sender
# %DISPLAYNAME% = The display name of the sender
# %SERVER% = The server of the sender
# %WORLD% = The world of the sender
# %MESSAGE% = The sent message
# %CC% = The chat color set by players
# %NC% = The name color set by players

modchat:
    format: "%CC%{%NC%%NAME%%CC%} %MESSAGE%"
    ccdefault: "b"
    ncdefault: "d"

adminchat:
    format: "%CC%{%NC%%NAME%%CC%} %MESSAGE%"
    ccdefault: "d"
    ncdefault: "b"
```
This section lets you control the format of the staff chats in game. There are two customisable colours that can be set for staff chat. The CHAT COLOUR, and the NAME COLOUR. Players can control these in game using the /mcc (for mod chat) and /acc (for admin chat) commands. %CC% represents the colour code they have chosen for chat colour, and %NC% represents the colour code set for name colour. `ccdefault` is the default chat colour, and `ncdefault` is the default name colour. These settings use the standard Minecraft colour codes.

***

```yaml

############################################################
# +------------------------------------------------------+ #
# |                        Other                         | #
# +------------------------------------------------------+ #
############################################################

# Set to false to disable the '/staff' staff list command
staff_list: true
```
Allows you to enable/disable the staff list command

***

```yaml

# MultiChat bypass command aliases (other than /multichatbypass)
multichatbypasscommand:
- mcb
- bypass
```
Allows you to set the command aliases for the multichatbypass command. Useful for giving it a more memorable name, or if you have a conflict between plugins.

***

```yaml
# MultiChat execute command aliases (other than /multichatexecute)
multichatexecutecommand:
- mcexecute
- mce
- gexecute
- gexe
- gcommand
```
Allows you to set the command aliases for the multichatexecute command. Useful for giving it a more memorable name, or if you have a conflict between plugins.

***

```yaml
# Control what aspects of chat are logged by MultiChat (useful for GDPR etc.)
privacy_settings:
    log_pms: true
    log_staffchat: true
    log_groupchat: true
```
This allows you to turn off chat logging for private messages, staff chats and group chats which might cause privacy concerns for some networks due to GDPR etc.

***

```yaml
# Settings for PremiumVanish
premium_vanish:
    prevent_message: true # Prevent players being able to /msg vanished staff
    prevent_staff_list: true # Prevent vanished staff showing up in /staff
    silence_join: true # Prevent vanished players sending a join message
```
This allows you to control to what extent MultiChat hooks with PremiumVanish (if it is enabled). You can stop your staff members being messaged when vanished (unless the player has multichat.chat.msg.vanished). And you can also stop your staff showing in the staff list unless the player has multichat.staff.list.vanished. The silence join option will make sure MultiChat respects vanished staff and does not display any join messages for them.

***

```yaml
# Legacy (PRE-1.16) Servers
# Listing servers here will mark them as 'LEGACY' servers
# RGB colour codes will be approximated to their nearest value (i.e. &a, &b and so on)
# This prevents them displaying in chat as &x...
legacy_servers:
- MyOldLegacyServerHere
```
Some servers running older versions of Minecraft (for example Sponge servers which run MC v1.12) cannot currently cope with the new RGB colour codes. As such, this option tells MultiChat to approximate all colour codes sent to that server to the nearest old style equivalent. Without this setting then there can be crashes. ViaVersion negates the need for this setting on SPIGOT servers, but SPONGE servers appear to crash when they encounter the new RGB codes, so by listing your servers here you will prevent any issues.

Please note, this is done on a best effort basis because this _SHOULD_ be handled by plugins such as ViaVersion and not by MultiChat.

***

### NOTE:

Global chat means that all servers attatched to your bungeecord network will share the same chat stream so that players can communicate between servers. You can exclude servers from this global chat by listing their name. If I had 3 servers, lobby, smp and pvp, but I wanted pvp to have a separate chat stream then I would have my config as such:

    global: true
    no_global:
    - pvp