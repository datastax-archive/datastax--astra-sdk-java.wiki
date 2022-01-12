This tutorial will guide through the steps to start coding with the java Astra SDK. 

> ℹ️ You can download the code here 📥 [Download](https://github.com/DataStax-Examples/astra-samples-java-sdk/tree/main/sdk-quickstart-astra)

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/quickstart-astra.png?raw=true" />

## :clipboard: Table of content

1. [Prerequisites](#1-prerequisites)
2. [Create your Astra Instance](#2-create-an-astra-instance)
3. [Create a token](#3-create-an-astra-token)
4. [Setup your project](#4-setup-your-project)
5. [Configuration](#5-configuration)
6. [Test All Apis](#6-test-all-apis)

## 1. Prerequisites

#### 📦 Java Development Kit (JDK) 8
- Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit**
- Validate your installation with

```bash
java --version
```

#### 📦 Apache Maven
- Use the [reference documentation](https://maven.apache.org/install.html) to install **Apache Maven**
- Validate your installation with

```bash
mvn -version
```
> [🏠 Back to Table of Contents](#clipboard-table-of-content)

## 2. Create an Astra Instance
> The astra instance creation procedure is also described in the [reference documentation](https://docs.datastax.com/en/astra/docs/creating-your-astra-database.html)

**`ASTRA DB`** is the simplest way to run Cassandra with zero operations at all - just push the button and get your cluster. No credit card required, $25.00 USD credit every month, roughly 5M writes, 30M reads, 40GB storage monthly - sufficient to run small production workloads.  

#### ✅ Step 2a:Click the `sign-in` button to login or register. 

You can use your `Github`, `Google` accounts or register with an `email`. With the latest make sure to chose a password with minimum 8 characters, containing upper and lowercase letters, at least one number and special character.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-login.png?raw=true" />

#### ✅ Step 2b: Create a Database

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-db-1.png?raw=true" />

- Use the following values when creating the database

|Field| Value|
|---|---|
|**database name**| `quickstart` |
|**keyspace**| `quickstart` |
|**Cloud Provider**| *Use the one you like, click a cloud provider logo,  pick an Area in the list and finally pick a region.* |

- ℹ️  `Create Database` button becomes enabled only when all fields are filled properly. Please use only lower cases and no space for a keyspace name.  

- ℹ️  You will see your new database `pending` in the Dashboard.The status will change to `Active` when the database is ready, this will only take 2-3 minutes. You will also receive an email when it is ready.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-db-pending.png?raw=true" />

**👁️ Walkthrough**

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-db.gif?raw=true" />

- ℹ️ No need to wait for the database to be in active mode to create a token

> [🏠 Back to Table of Contents](#clipboard-table-of-content)

## 3. Create an Astra Token

> The Astra token creation procedure is also described in the [reference documentation](https://docs.datastax.com/en/astra/docs/manage-application-tokens.html)

#### ✅ Step 3a : Open the Organization settings panel

On the top left hand corner locate the panel `Current Organization` with your email address. Use the chevron down **&#8964;** to open the menu and pick `Organizations Settings`

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-token-1.png?raw=true" />

#### ✅ Step 3b: Open the token management page

On the new page, select `Token Management` in the menu. Then use the `Select Roles` combo to select `Organization Administrator` role. This is the administrator of your tenant with all permissions.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-token-2.png?raw=true" />

#### ✅ Step 3c: Save the token as a CSV. The values of `clientSecret` and `token` will not be shown to you later for security reasons. Do not share those values and never commit them on github.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-token-3.png?raw=true" />

**👁️ Walkthrough**

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-create-token.gif?raw=true" />

> [🏠 Back to Table of Contents](#clipboard-table-of-content)

## 4. Setup your project

#### ✅ Step 4a: Create the project `sdk-quickstart-astra` with a maven archetype

```bash
mvn archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.4 \
  -DgroupId=com.datastax.tutorial \
  -DartifactId=sdk-quickstart-astra \
  -Dversion=1.0.0-SNAPSHOT \
  -DinteractiveMode=false
```

#### ✅ Step 4b: Delete folder `src/test/java`, we will experiment with a main class.

#### ✅ Step 4c: Import the project favorite IDE, and replace the `pom.xml` with the following XML.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.datastax.tutorial</groupId>
  <artifactId>sdk-quickstart-astra</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <name>sdk-quickstart-astra</name>
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>
  <dependencies>
    <dependency>
	  <groupId>com.datastax.astra</groupId>
	  <artifactId>astra-sdk</artifactId>
	  <version>0.2.5</version>
    </dependency>
  </dependencies>
</project>
```

ℹ️**Informations:**

- We removed the Junit as we will work a main class.
- We added the latest version [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/) of dependency to the `astra-sdk`.

> [🏠 Back to Table of Contents](#clipboard-table-of-content)

## 5. Configuration

#### ✅ Step 5a: Initializing Astra client

`AstraClient` is the only class you will have to work with, you should then leverage on the fluent api. 

Rename `App.java` to `QuickstartAstra.java` and update the class accordingly.

```java
public static void main(String[] args) {
  try (AstraClient astraClient = configureAstraClient()) {
    Optional<Database> db = astraClient.apiDevopsDatabases().databaseByName("quickstart").find();
    System.out.println("databaseId=" + db.get().getId());
    System.out.println("databaseRegion=" + db.get().getInfo().getRegion());
    System.out.println("keyspace=" + db.get().getInfo().getKeyspace());
  }
}
public static AstraClient configureAstraClient() {
  return AstraClient.builder()
    // Provide the value of your token
    .withToken("AstraCS:BWuMi...")
    .build();
}
```

#### ✅ Step 5b: Execute the main class `QuickstartAstra.java`

To run the application you can either use your IDE or maven

```
mvn exec:java -Dexec.mainClass=com.datastax.tutorial.QuickStartAstra
```


**👁️ Expected output**

```bash
09:31:33.124 com.datastax.astra.sdk.config.AstraClientConfig : Initializing [AstraClient]
09:31:33.521 com.datastax.astra.sdk.AstraClient              : + API(s) Devops     [ENABLED]
09:31:33.524 com.datastax.astra.sdk.AstraClient              : + API(s) CqlSession [DISABLED]
09:31:33.524 com.datastax.astra.sdk.AstraClient              : + API(s) Document   [DISABLED]
09:31:33.524 com.datastax.astra.sdk.AstraClient              : + API(s) Rest       [DISABLED]
09:31:33.524 com.datastax.astra.sdk.AstraClient              : + API(s) gRPC       [DISABLED]
09:31:33.524 com.datastax.astra.sdk.AstraClient              : AstraClient has been initialized.

databaseId=d7d49808-9f08-403b-84e5-19ae47d1da69
databaseRegion=eu-central-1
keyspace=quickstart
```

ℹ️ **Informations:**

* Look at the output above. As we provided *ONLY* the token not all apis are available. `[DISABLED]` vs `[ENABLED]` We have used the devops databases API to retrieve some meta data of the database we created just before and want to use.

```java
Optional<Database> db = astraClient.apiDevopsDatabases().databaseByName("quickstart").find();
```

* Based on parameters provided in the builder: the 5 stargate apis *(cql,rest,doc,graphQL,grpc)* and 3 devops apis *(databases, organizations, streaming)* will be enabled or not.

* As `CqlSession` is stateful you need to close it at the application shutdown. `AstraClient` is no different, if you enable Cql api, you need to close it at the application shutdown. To cope with this constraint the class is `Autocloseable`.

#### ✅ Step 5c: Update configuration for `AstraClient.builder`

Please find below the core attributes to use to initialize the client (there are more describe in [Configuring AstraClient](https://github.com/datastax/astra-sdk-java/wiki/Reference-Configuration-Astra) but for now let us keep it straight forward.

| Param Name  | DevOps | Rest, GraphQL, gRPC | Native Drivers | Pulsar Client
|---|---|---|---|---|
| `withToken` (part of token) | `required` | `required` | `optional` | `required` |
| `withClientId` (part of token) | `optional` |  -- |`optional` | -- | 
| `withClientSecret` (part of token) | `optional` | -- |`optional` | -- | 
| `withDatabaseId` | -- | `required` |  `required` | -- | 
| `withDatabaseRegion` | -- | `required` |  `required` | -- | 
| `withKeyspace` | -- |  -- |`optional` | -- | 
| `withSecureConnectBundleFolder` | -- | -- | `optional` | -- | 

All the 3 parameters `databaseId`, `databaseRegion` and `keyspace` in your configuration. They have been displayed in **Step 5b**. 
*(change the code below with your values).* The 3 values can all be picked from the dashboard screens on Astra UI.

*DatabaseId* in main Dashboard
<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-config-1.png?raw=true" />

*DatabaseRegion* and *Keyspace*  in DB dashboard
<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-config-2.png?raw=true" />

```java
public static AstraClient configureAtraClient() {
  return AstraClient.builder()
    .withToken("AstraCS:......")
    .withDatabaseId("d7d49808-9f08-403b-84e5-19ae47d1da69")
    .withDatabaseRegion("eu-central-1")
    .withKeyspace("quickstart")
    .build();
}
```

Now if you reexecute the code, all Apis are enabled.

**👁️ Expected output**
```bash
com.datastax.astra.sdk.config.AstraClientConfig: Initializing [AstraClient]
com.datastax.astra.sdk.AstraClient             : + API(s) Devops [ENABLED]
com.datastax.astra.sdk.AstraClient             : + Using db with id [d7d49808-9f08-403b-84e5-19ae47d1da69] and region [eu-central-1]
com.datastax.astra.sdk.AstraClient             : + Downloading bundles in: [/Users/cedricklunven/.astra]
com.datastax.astra.sdk.AstraClient             : + Credentials used for Cql clientId/clientSecret
com.datastax.stargate.sdk.StargateClient       : Initializing [StargateClient]
com.datastax.stargate.sdk.StargateClient       : + Stargate nodes #[[1] in [[eu-central-1]
com.datastax.stargate.sdk.StargateClient       : + CqlSession   :[ENABLED] with keyspace [quickstart]
com.datastax.stargate.sdk.rest.ApiDataClient   : + API Data     :[ENABLED]
com.datastax.stargate.sdk.doc.ApiDocumentClient: + API Document :[ENABLED]
com.datastax.stargate.sdk.gql.ApiGraphQLClient : + API GraphQL  :[ENABLED]
com.datastax.stargate.sdk.grpc.ApiGrpcClient   : + API Grpc     :[ENABLED]
com.datastax.astra.sdk.AstraClient             : [AstraClient] has been initialized.

databaseId=d7d49808-9f08-403b-84e5-19ae47d1da69
databaseRegion=eu-central-1
keyspace=quickstart
com.datastax.stargate.sdk.StargateClient       : Closing CqlSession.
```

Notice that now all Apis are enabled. Let us create small methods to illustrate each of those.

> [🏠 Back to Table of Contents](#clipboard-table-of-content)

## 6. Test All Apis

#### ✅ Step 6a: Check you can invoke each Api. Add the following utilities methods in `QuickStartAstra.java`

```java
public static void testDevopsOrganizationApi(AstraClient astraClient) {
  System.out.println("\n[DEVOPS/ORGANIZATION]");
  Optional<Role> role = astraClient
   .apiDevopsOrganizations()
   .findRoleByName(DefaultRoles.ORGANIZATION_ADMINISTRATOR.getName());
  System.out.println("+ Organization Administrator Role id=" + role.get().getId());
}
    
public static void testDevopsStreamingApi(AstraClient astraClient) {
   System.out.println("\n[DEVOPS/STREAMING]");
   Map<String, List<String>> clouds = astraClient.apiDevopsStreaming().providers();
   System.out.println("+ Available Clouds to create tenants=" + clouds);
}
    
public static void testDevopsDatabaseApi(AstraClient astraClient) {
  System.out.println("\n[DEVOPS/DATABASE]");
  Optional<Database> db = astraClient.apiDevopsDatabases().databaseByName("quickstart").find();
  System.out.println("+ databaseId=" + db.get().getId());
  System.out.println("+ databaseRegion=" +db.get().getInfo().getRegion());
  System.out.println("+ keyspace=" +db.get().getInfo().getKeyspace());
}
    
public static void testCqlApi(AstraClient astraClient) {
  System.out.println("\n[STARGATE/CQL]");
  CqlSession cqlSession = astraClient.cqlSession();
  System.out.println("+ Cql Version (cql)   : " + cqlSession
    .execute("SELECT cql_version from system.local")
    .one().getString("cql_version"));
}
    
public static void testRestApi(AstraClient astraClient) {
  System.out.println("\n[STARGATE/DATA]");
  System.out.println("+ Keyspaces (rest)    : " + astraClient.apiStargateData()
    .keyspaceNames().collect(Collectors.toList()));
}
    
public static void testDocumentaApi(AstraClient astraClient) {
  System.out.println("\n[STARGATE/DOCUMENT]");
  System.out.println("+ Namespaces (doc)    : " + astraClient
     .apiStargateDocument()
     .namespaceNames()
     .collect(Collectors.toList()));
}
    
public static void testGraphQLApi(AstraClient astraClient) {
   System.out.println("\n[STARGATE/GRAPHQL]");
   System.out.println("+ Keyspaces (graphQL) : " + astraClient
     .apiStargateGraphQL()
     .cqlSchema()
     .keyspaces());
}
    
public static void testGrpcApi(AstraClient astraClient) {
   System.out.println("\n[STARGATE/GRPC]");
   System.out.println("+ Cql Version (grpc)  : " + astraClient
     .apiStargateGrpc()
     .execute("SELECT cql_version from system.local")
     .one().getString("cql_version"));
}
```

#### ✅ Step 6b: Update the `main` method accordingly:

```java
public static void main(String[] args) {
  try (AstraClient astraClient = configureAtraClient()) {

    // Devops
    testDevopsStreamingApi(astraClient);
    testDevopsOrganizationApi(astraClient);
    testDevopsDatabaseApi(astraClient);
    
    // Stargate
    testCqlApi(astraClient);
    testRestApi(astraClient);
    testDocumentaApi(astraClient);
    testGraphQLApi(astraClient);
    testGrpcApi(astraClient);
  }
}
```

**👁️ Expected Output**

```bash
[DEVOPS/STREAMING]
+ Available Clouds to create tenants={aws=[useast2, useast1, uswest2], azure=[westus2], gcp=[useast4, europewest1]}

[DEVOPS/ORGANIZATION]
+ Organization Administrator Role id=ad0566b5-2a67-49de-89e8-92258c2f2c98

[DEVOPS/DATABASE]
+ databaseId=d7d49808-9f08-403b-84e5-19ae47d1da69
+ databaseRegion=eu-central-1
+ keyspace=quickstart

[STARGATE/CQL]
+ Cql Version (cql)   : 3.4.5

[STARGATE/DATA]
+ Keyspaces (rest)    : [data_endpoint_auth, datastax_sla, quickstart, system_traces, system_auth, system, system_schema]

[STARGATE/DOCUMENT]
+ Namespaces (doc)    : [data_endpoint_auth, datastax_sla, quickstart, system_traces, system_auth, system, system_schema]

[STARGATE/GRAPHQL]
{ keyspaces { name } }
+ Keyspaces (graphQL) : {"data":{"keyspaces":[{"name":"data_endpoint_auth"},{"name":"datastax_sla"},{"name":"quickstart"},{"name":"system_traces"},{"name":"system_auth"},{"name":"system"},{"name":"system_schema"}]}}

[STARGATE/GRPC]
+ Cql Version (grpc)  : 3.4.5
```

> **Reminder:** You can download the code here 📥 [Download](https://github.com/DataStax-Examples/astra-samples-java-sdk/tree/main/sdk-quickstart-astra)

**Congratulations:** , you are ready to explore each Api leveraging the fluent api.

> [🏠 Back to Table of Contents](#clipboard-table-of-content)
