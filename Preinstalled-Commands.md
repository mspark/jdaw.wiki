# Overview 


| Trigger  | Arguments                      | Needed permissions |   |   |
|----------|--------------------------------|--------------------|---|---|
| botcheck | none                           | MANAGE_SERVER      |   |   |
| ping     | none                           | none               |   |   |
| prefix   | First argument: the new prefix | MANAGE_SERVER      |   |   |

## Botcheck
Check if all configured discord bots are on a guild. The command only works on the main bot and will only check for all other configured ones. If one or more bots missing on the the guild, invites will be generated for them.

## Ping
Replies with pong. Just for maintenance. 

## Set Prefix

# Disabling commands
You can disable commands by excluding the package `de.mspark.jdaw.commands` from your component scan. This can look like this:

```java
@ComponentScan(
    basePackages = { "de.mspark.jdaw", "ownpackage" },
    excludeFilters = {@Filter(type = FilterType.REGEX, pattern="de.mspark.jdaw.commands.*")}
)
```
If you want to disable single commands, you can use the FilterType: `@Filter(type = FilterType.ASSIGNABLE_TYPE, classes = PingCommand.class)`
