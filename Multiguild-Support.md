JDAW allows a unique configuration per discord server. The configuration according to [[ Bot-Configuration ]] still must be done globally and affects each bot. Some configuration will be treated as default which can be overwritten by each guild. 
Currently guild configuration contains:
- own prefix
- own channel whitelist for commands

When guild support is enabled, the global configuration is always the default value until a guild administrator changes 

## Enabling per guild configuration
Enabling the guild configuration is done by providing any implementation of the `de.mspark.example.jdaw.guild.GuildRepository` interface. For providing bean, see this guide: https://www.baeldung.com/spring-bean

You can access the configuration via the `GuildConfigService` which is available via dependency injection in every command. 

# Further Tips

## Spring Data
The `GuildRepository` interface is designed to be compatible with springs `CrudRepository. Thus it can used to provide the bean. Below is an example how to enable it.

Requirements:
- Spring data jpa as dependency
- Spring boot as dependency
- driver dependency (here H2)


Define bean:
```java
@Repository
public interface GuildCrudRepo extends CrudRepository<CustomGuildConf, Long>, GuildRepository {}
```

Setup entity scan in main class:

```java
@SpringBootApplication
@ComponentScan({ "de.mspark.jdaw", "de.mspark.example" })
@EntityScan({"de.mspark.jdaw"}) // <----
public class App {
    public static void main(String[] args) {
```


And then set the persistence backend in the application property. An example which uses a CrudRepository with H2 can be found here https://github.com/mspark/example-jdaw