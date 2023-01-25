# Changelog

JDAW has a simple changelog (trigger: `changelog`) command inbuild. It looks like this:
It can parse files with the following layout:
```
Version 1.0.0
- Change 1
- Change 2-3
####
Version 0.0.1
- change0
####
```

## Configuration

- To enable it, use the `JdawInstanceBuilder.withChangelog(String)` method. You have to provide a path to the changelog file.
- When using the Changelog command, you need to set a HelpConfig with `JdawInstanceBuilder.enableHelpCommand(HelpConfig)`. It is used inside the changelog embed.

Example:

```java
new JdawInstanceBuilder(config)
    .addCommand(cmds.toArray(TextCommand[]::new))
    .withChangelog("src/main/resources/changelog.txt")
    .enableHelpCommand(helpconfig)
    .buildJdawInstance();
```

## Misc
Upcoming Features:
- send to well known channels or private DMs
- give a date for each version
- implement a way to set upcoming versions