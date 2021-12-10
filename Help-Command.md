JDAW provides a help command which generated the embeds for you. For information on how to writing a command, visit [[ Writing-commands ]]

## Navigation
The help page is generated like a tree.
```
help
├── anothercommand
├── botcheck
└── ping
```
Just the "help" (with the correct prefix) writes a short description of the bot and prints all available commands to the user. When a user has not enough permission to invoke a specific command, either he is no global bot admin or he has insufficient permission in the guild, it won't be shown on his help page. When a command is configured to not generate a help page, it wont be visible too. 

The first argument of the help page specifies the help page of a command. For example "help botcheck" will print the help page of the BotCheck command. 

![Example Usage in Discord](https://raw.githubusercontent.com/mspark/jdaw/ft_multiGuild/pictures/helppage.png)

## Configuration
In order to use the help command you have to enable it by providing an implementation of `GlobalHelpCommand` as bean. By using the `@EnableHelpComponent` this is automatically done. 


## Full example

```java
@EnableHelpCommand
public class HelpCommand extends GlobalHelpCommand {

    public HelpCommand(JDAWConfig conf, GuildConfigService gc, JDAManager jdas, List<Command> allLoadedCmds) {
        super(conf, gc, jdas, allLoadedCmds);
    }

    @Override
    public String botDescription() {
        return """
                This is a example project for JDAW with a few commands.
                """;
    }

    @Override
    public String botName() {
        return "testbot";
    }

}
```  

