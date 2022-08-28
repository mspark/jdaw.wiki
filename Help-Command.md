JDAW provides a help command which generated the embeds for you. For information on how to writing a command, visit [[ Writing-commands ]]

## Navigation
The help page is build like a tree. On the top is the "main" or "global" help page which describes the bot itself and shows all configured commands. Each  
```
help
├── anothercommand
├── botcheck
└── ping
```
When a user writes just "help" (with the correct prefix) the global help page is prompted. When a user has not enough permission to invoke a specific command, either he is no global bot admin or he has insufficient permission in the guild, it won't be shown on his help page. When a command is configured to not generate a help page, it wont be visible too. 

The first argument of the help page specifies the help page of a command. For example "help botcheck" will print the help page of the BotCheck command. 

![Example Usage in Discord](https://raw.githubusercontent.com/mspark/jdaw/master/pictures/helppage.png)

## Configuration and Usage


In order to use the help command you have to provide an implementation of `HelpConfig` to the `JdawInstanceBuilder` via the ` enableHelpCpmmand(HelpConfig)` method. Then, if a concrete command overrides the `commandHelpPage()`-method, the given help page is shown in the global help page. See the example below.
 


```java
class TestCommand extends TextCommand {
    //.....

    @Override
    public MessageEmbed commandHelpPage() {
        return new EmbedBuilder().setDescription("Just a test command. See all arguments below:")
                .addField(new Field("hallo", "The bot will reply with hallo!", false))
                .build();
    }

}
public class App {
    private static JdawConfig ownConfig() { /* .... */ }

    // This enabled a global help command
    private static HelpConfig helpConfig() {
        return new HelpConfig() {
            
            @Override
            public String botName() {
                return "testbot";
            }
            
            @Override
            public String botDescription() {
                return "Bot for testing - this is shown at the global help page";
            }
        };
    }

    public static void main(String[] args) {
        new JdawInstanceBuilder(ownConfig())
            .addCommand(new TestCommand())
            .enableHelpCommand(helpConfig())
            // more config....
            .buildJdawInstance();
    }
}
```

