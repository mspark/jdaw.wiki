JDAW allows a unique configuration per discord server. The configuration according to [[ Bot-Configuration ]] still must be done globally and affects each bot. But some configuration like can be overwritten by each guild. The current overrides are: 
- own prefix 
- own channel whitelist for commands

When the guild support is enabled, the global configuration is always the default value until a person on the guild changes them. The person must have the MANAGE_SERVER permission.  

## Enabling per guild configuration
Enabling the guild configuration is done by providing any implementation of the `de.mspark.jdaw.guilds.GuildRepository` interface. For this use the method `JdawInstanceBuilder#enableGuildSpecificSettings(GuildRepository)`.

# Further Tips

## Querying the Configuration inside a TextCommand
You may write text commands which need access to the guild specific settings. If you don't want to create an own infrastructure to do that, you can override  the `TextCommand#onJdaRegistration(JdawState)` to access the the `JdawState` which holds an instance of  `GuildSettingsFinder` which will be used by JDAW to query the configuration.

```java
class ExampleCommand extends TextCommand [
    private GuildSettingsFinder finder;

    // .....
    @Override
    public void onJdaRegistration(JdawState stateOnRegistration) {
        this.finder = stateOnRegistration.guildConfig();
    }

}

```

## Spring Data
The `GuildRepository` interface is designed to be compatible with springs `CrudRepository. Thus it can used to provide the bean. Below is an example how to enable it.

Requirements:
- Spring data jpa as dependency
- Spring boot as dependency
- driver dependency (here H2)


Define bean:
```java
@Repository
interface GuildCrudRepo extends CrudRepository<SingleGuildSettings, Long>, GuildRepository {
    
    @Override
    default SingleGuildSettings createAndSaveNew(Long guildId, String prefix) {
        var setting = new SingleGuildSettings(guildId, prefix);
        save(setting);
        return setting;
    }
}
```

Setup entity scan in main class:

```java
@SpringBootApplication
@EntityScan({"de.mspark.jdaw"}) // <----
public class App {
    public static void main(String[] args) {
```


And then set the persistence backend in the application property. An example which uses a CrudRepository with H2 can be found here https://github.com/mspark/example-jdaw/tree/rf_springless/richExample_withSpring 