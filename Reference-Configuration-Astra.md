Reference Configuration Astra

**Maven dependency in `pom.xml`**

```xml
<dependency>
  <groupId>com.datastax.astra</groupId>
  <artifactId>astra-sdk</artifactId>
  <version>${SDK-version}</version>
</dependency>
```

**Gradle dependency in `build.gradle`**

```yaml
dependencies {
    astra_sdk 'com.datastax.astra:astra-sdk:${sdk-version}'
}
```

## Initialising SDK to work with [Astra](astra.datastax.com)

**📘 (a) Prerequisite: Setup Astra your Instance**

You will need an Astra account and some credentials (Astra Token). Based on the provided parameters the underlying Apis will be enabled or not. *(devops, rest data, rest document graphQL, pulsar client)*

Please follow those 2 tutorials to set up your Astra instance:
* [Create an Astra instance](https://docs.datastax.com/en/astra/docs/creating-your-astra-database.html)
* [Create an Astra token](https://docs.datastax.com/en/astra/docs/manage-application-tokens.html)

**📘 (b) Setup `AstraClient` object**

```java
AstraClient client = AstraClient.builder()
 .databaseId("astra_cluster_id")           // Unique identifier for your database instance
 .cloudProviderRegion("astra_db_region")   // Cloud Provider region picked for you instance
 .keyspace("ks1")                          // (optional) Set your keyspace

 .appToken("AstraCS:......")               // App Token will be used as ApiKey for Devops, Docs and REST Api.
 .clientId("TWRvjlcrgfZYfhcxGZhUlAAA")     // Will be used as your username
 .clientSecret("7xKSrZPLbWxDJ0WXyj..")     // Will be used as your password

 .secureConnectBundle("/tmp/sec.zip")      // (optional) if not provided download in ~/.astra
 .build();
```

**📘 (c) Overview of parameters for `AstraClient.builder`**

| Param Name  | DevOps API | REST and Docs API | GraphQL API | CqlSession API | Pulsar Client
|---|---|---|---|---|---|
| `appToken` (part of token) | `required` | `required` | `required` | -- | `required` |
| `clientId` (part of token) | `optional` |  -- |  -- |`required` | -- | 
| `clientSecret` (part of token) | `optional` | -- |  -- |`required` | -- | 
| `databaseId` | -- | `required` |  `required` | `required` | -- | 
| `database Cloud Region` | -- | `required` |  `required` |`required` | -- | 
| `keyspace` | -- |  -- |  -- |`optional` | -- | 
| Secure Connect Bundle | -- | -- |  -- | `optional` | -- | 
