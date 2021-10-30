Reference Configuration Stargate


## Initialising the SDK with Local Stargate

Astra is not required to work with the SDK. A standalone installation of Stargate exposes Rest,Document, Graph Apis but also the `CqlSession`. 

**📘 (a) Setup Stargate Instance**

To install `Stargate` on your environment please check out the [following guide](https://stargate.io/docs/stargate/1.0/developers-guide/install/install_cass_3x.html)

Instead of the token shown for Astra, you will use a `user` and a `password` and will authenticate against a dedicated `authenticationUrl`. Make sure to create a user at the Cassandra level and enable RBAC.

**📘 (b) Setup `StargateClient` wrapper**

```java
StargateClient client = StargateClient.builder()
  .username("k8ssandra-superuser")           // Mandatory username
  .password("JxzrPOnvDGqfEOQ0EySQ")          // Mandatory password
  .endPointAuth("http://localhost:8081")     // Mandatory authencation url, defaulting to http://localhost:8081
  .endPointRest("http://localhost:8082")     // Rest and Document Apis
  .endPointGraphQL("http://localhost:8080")  // GraphQL Api
  
  // Cqlsession Only
  .addCqlContactPoint("127.0.0.", 9042)      // Contact Point
  .localDc("dc1")                            // Local Datacenter is mandatory driver 4x+
  .keypace("ks1")                            // (optional) Set your keyspace
  .build();
```

**📘 (c) Overview of parameters for `StargateClient.builder`**

| Param Name  | REST and Doc APIs | GraphQL API | CqlSession API |
|---|---|---|---|
| username | `required` | `required` | `required` |
| password | `required` | `required` |  `required` |
| Authentication endpoint | `required` | `required` | -- |
| Rest Api endpoint | `required` | -- | -- |
| GraphQL Api endpoint | -- | `required` | -- |
| Contact Points | -- | -- | `required` |
| Local DataCenter Name (`localDc`)| -- | -- | `required` |
| keyspace | -- |  -- | `optional` |