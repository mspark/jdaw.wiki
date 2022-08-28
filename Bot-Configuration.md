## Outdated Page

This page describes the setup and configuration of a bot which uses JDAW. 

# Providing Configuration
In order to run the JDAW applications you need to provide a bean for `JDAWConfig`. You can use every spring method for this. Below you can find two examples:

## Bean configuration
You can provide the configuration values by creating a bean. For this you create a class with the `@Coniguration` annotation and by implementing the `JDAWConfig` interface. This can look like this: 

```java
@Configuration
class Config {
    @Bean
    public JDAWConfig jdawConfig() {
        return new JDAWConfig() {    
            @Override
            public String prefix() {
                return "$";
            }
       
            @Override
            public String[] apiTokens() {
                return new String []{ "", "" /* tokens here - first is main*/ };
            }
        };
    }
}
```

## Load from file

A different option is to load your information from a property file. Look [here](https://www.baeldung.com/properties-with-spring) for more information. A basic example can look like this:

```java
@ConstructorBinding /* Remove when updating to Spring 2.6 */
@ConfigurationProperties(prefix = "bot")
public record Config(String prefix,String[] apiTokens) implements JDAWConfig {}
```
For this you need to add the `@ConfigurationPropertiesScan({"ownpackage"})` to you main class. 


# JDA Builder
JDA is the implementation of the discord api and provides the most discord functions. JDAW takes care of the basic JDA configurations like login and providing the discord bot api tokens. In some cases it is necessary to modify the JDA configuration to enable or disable features. The best example is the member caching. By default the bot only caches members which he has seen so far. If you want to load every member into the cache right from the start, you need to enable the member intent in your bot developer settings (https://discord.com/developers/applications) and modify the JDA configuration to your needs. 

Modifying the configuration is done by providing a bean for `JDAConfigurationVisitor`. An example for enabling member caching:

```java 
@Configuration
public class Config {
    @Bean
    public JDAConfigurationVisitor jdaConfigurationVisitor() {
        return jda -> jda.setChunkingFilter(ChunkingFilter.ALL)
                .setMemberCachePolicy(MemberCachePolicy.ALL)
                .enableIntents(GatewayIntent.GUILD_MEMBERS);
    }
}
```