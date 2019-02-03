MultiChat includes a powerful private messaging module to allow players on your network to chat to each other privately.  It is possible to disable this feature in the config, and similarly to global chat you can exempt some servers on your network from the feature if you wish.

The default messaging command is

**`/msg`**

But you can also specify aliases to this command in `config.yml`, by default the aliases are as such:

    msgcommand:
    - m
    - message
    - t
    - tell
    - w
    - whisper
    - chat
    - pm

You can add to or remove items from this list, just use `/multichat reload` for your changes to take effect.

The command format is:

**`/msg <player> [message]`**

If you leave the message blank then your chat will be toggled to only send to that player. To disable the toggle simply type the same command again. (_This feature can also be disabled in `config.yml`_)

To reply to the latest private message you have either sent or received you can use the command:

**`/r <message>`**

The following aliases are also present:

    rcommand:
    - reply
    - respond

Once again you can edit this list in the config as you choose.

To use these commands you must have the following permission:

`multichat.chat.msg`

***

Social spy allows staff members to view the private messages sent by all players on the network in order to monitor them. It is off by default, you can enable (or disable) it by using:

**`/socialspy`**

The aliases are once again in the config:

    socialspycommand:
    - spy
    - sspy

You will need to have the following permission node to use socialspy:

`multichat.staff.spy`

If a previous staff member had social spy enabled then they are demoted, no need to worry, they will only be able to see messages if they also have the permission!

If you want higher ranked staff to be able to chat without other staff online seeing any conversation involving them then use the permission:

`multichat.staff.spy.bypass`

**NOTE: **that their messages will still be recorded in the console.

Next, why not take a look at the [helpme command](https://github.com/MultiChat/Development/wiki/HelpMe-Command)