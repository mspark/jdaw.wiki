Pre-installed commands are mainly maintainance commands which can be useful for every use case. To disable them you can use the `JdawInstanceBuilder#disableMaintenanceCommands()` method.



# Overview 


| Trigger  | Arguments                      | Needed permissions | Help Page  |   |
|----------|--------------------------------|--------------------|------------|---|
| botcheck | none                           | MANAGE_SERVER      |   YES      |   |
| ping     | none                           | none               |   NO       |   |
| prefix   | First: the new prefix  | MANAGE_SERVER  |   NO       |   |
| mlist     | none                          | IS BOT ADMIN       |   NO       |   |

## Botcheck
Check if all configured discord bots are on a guild. The command only works on the main bot and will only check for all other configured ones. If one or more bots missing on the the guild, invites will be generated for them.

## Ping
Replies with pong. 

## Set Prefix
This command is not enabled by default and will only be available when manually enabled by providing an instance of `GuildRepository` to the `JdawInstanceBuilder#enableGuildSpecificSettings`. For more information see [[ Multiguild-Support ]].

## List
The `mlist` command lists all the available commands regardless of whether a help page exists. 

