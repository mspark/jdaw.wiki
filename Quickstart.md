Minimal example

```java
import java.util.List;

import de.mspark.jdaw.cmdapi.TextCommand;
import de.mspark.jdaw.startup.JDAWConfig;
import de.mspark.jdaw.startup.JdawInstanceBuilder;
import net.dv8tion.jda.api.entities.Message;


class TestCommand extends TextCommand {

    @Override
    public String trigger() {
        return "test";
    }

    @Override
    public String description() {
        return "Test command";
    }

    @Override
    public void onTrigger(Message msg, List<String> cmdArguments) {
        if (cmdArguments.get(0).equalsIgnoreCase("hallo")) { // will trigger on ?test hallo
            msg.reply("hallo!").submit();
        } else {
            msg.reply("You invoked test without arguments").submit();
        }
    }

}

class OwnJdawConfig implements JDAWConfig {

    @Override
    public String defaultPrefix() {
        return "?";
    }

    @Override
    public String[] apiTokens() {
        return new String[] {"sadasdjaskldajsdklasjdkalsdjskldj"};
    }
    
}

public class App {
    
    public static void main(String[] args) {
        new JdawInstanceBuilder(new OwnJdawConfig())
            .addCommand(new TestCommand())
            .buildJdawInstance();
    }
}

```