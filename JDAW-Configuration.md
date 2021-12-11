TODO

```java
@Bean
public JDAConfigurationVisitor jdaConfigurationVisitor() {
    return jda -> jda.setChunkingFilter(ChunkingFilter.ALL)
            .setMemberCachePolicy(MemberCachePolicy.ALL)
            .enableIntents(GatewayIntent.GUILD_MEMBERS);
}
```