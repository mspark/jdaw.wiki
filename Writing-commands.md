The `Command` with the `CommandProperties` annotation provides an easy and fast method to create discord commands. All commands are spring components and thus they are available as bean.


***


## `@CommandProperties` annotation 
The command properties is necessary to basic attributes of the command like needed permissions or a trigger. JDAW takes care of everything then. The annotation itself marks the class as component so dependency injection is available. The full properties explained:


|      Property Name     | Default value | Description                                                                                                                                                                     |
|:----------------------:|:-------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| trigger                | Mandatory     | Gives the command a name. In combination with the prefix, this can be used for executing the command via discord.                                                               |
| userChannelPermissions | allow all     | currently not in use                                                                                                                                                            |
| userGuildPermissions   | allow all     | Defines the necessary permissions of the invoking user in order to process the command. The user will be informed if requests get denied.                                       |
| botGuildPermissions    | nothing       | Defines the necessary permissions the bot itself needs in order to proceed the request. When the bot has not enough permissions on a guild, it will inform the requesting user. |
| botAdminOnly           | false         | If a command is executable by global admins only. The global admins aren't specific to a guild and provided by the JDAWConfig                                                   |
| executableWihtoutArgs  | false         | Specifies if the command needs additional arguments. When set to false (default) the first argument can't be empty.                                                             |
| description            | Mandatory     | Short description of the command. It is used the generated command overview (the help command).                                                                                 |
| helpPage               | true          | Indicates if a help page should be generated for a command. The global help commands must be activated, otherwise this setting is ignored.                                      |
| privateChatAllowed     | false         | If a command is accessible through private chat. When set to false (default) a command can only be executed on guilds.                                                          |

## `Command` class
By extending from this class you provide the functionality of the command. Two methods must be implemented:

*  `void doActionOnCmd(Message msg, List<String> cmdArguments)` Defines the actual behavior. The message contains the content which triggered the content. The cmdArguments contains everything after the trigger word. When the `executableWihtoutArgs` property is set to false, this can never be empty. 
*  `MessageEmbed fullHelpPage()`: Gives a full help page. You maybe want to add all available sub commands here as well. It can be null when the `helpPage` property is set to false.

Inside the command class you get the option to balance a command. Look (here)[todo] for further information.

## Full example
```java 

@CommandProperties(trigger = "ping", description = "Replies with pong", helpPage = false, executableWihtoutArgs = true)
public class PingCommand extends Command {
 
    // spring dependency injection
    public PingCommand(JDAWConfig conf, GuildConfigService gc, JDAManager jdas) {
        super(conf, gc, jdas, DistributionSetting.MAIN_ONLY);
    }

    @Override
    public void doActionOnCmd(Message msg, List<String> cmdArguments) {
        msg.reply("pong").submit();
    }

    @Override
    protected MessageEmbed fullHelpPage() {
        return null;
    }

}


```