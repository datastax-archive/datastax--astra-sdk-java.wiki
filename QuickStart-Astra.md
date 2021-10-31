This tutorial will guide through the steps to start coding with the java Astra SDK. The code is a standalone java class, the project is available [here](https://github.com/datastax/astra-sdk-java/tree/main/docs/samples/sdk-quickstart-astra).

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/quickstart-astra.png?raw=true" />

## Table of content

1. [Prerequisites](#1-prerequisites)
1. [Create your Astra Instance](#1-prerequisites)
2. [Create a token](#2-start-stargate)
3. [Setup your project](#3-setup-your-project)
4. [Configuration](#4-configuration)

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

#### ✅ Step 4b: Import the project favorite IDE and replace the `pom.xml` with the XML below.

Latest Astra SDK version on : [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/)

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
	  <version>0.2.0</version>
    </dependency>
  </dependencies>
</project>
```
**Maven dependency in `pom.xml`**

```xml
<dependency>
  <groupId>com.datastax.astra</groupId>
  <artifactId>astra-sdk</artifactId>
  <version>${SDK-version}</version>
</dependency>
```

#### ✅ Step 4c: Delete folder `src/test/java`, we will experiment with a main class.

## 5. Configuration

#### ✅ Step 5a: Initialize Astra client

`AstraClient` is the only class you will have to work with, you should then leverage on the fluent api. 

Rename `App.java` to `QuickstartAstra.java` and update the class accordingly.

```java
public static void main(String[] args) {
  try (AstraClient astraClient = configureAstraClient()) {
    // work with Stargate
  }
}
public static AstraClient configureAstraClient() {
  return AstraClient.builder()
    .build();
}
```

ℹ️ **Informations**


* Based on parameters provided in the builder: the 5 apis *(cql,rest,doc,graphQL,grpc)* , the devops apis and the pulsar apis will be enabled of not

* As `CqlSession` is stateful you need to close it at the application shutdown. `AstraClient` is no different, if you enable Cql api, you need to close it at the application shutdown. To cope with this constraint the class is `Autocloseable`.

* Overview of parameters for `AstraClient.builder`**

| Param Name  | DevOps API | REST and Docs API | GraphQL API | CqlSession API | Pulsar Client
|---|---|---|---|---|---|
| `withToken` (part of token) | `required` | `required` | `required` | -- | `required` |
| `withClientId` (part of token) | `optional` |  -- |  -- |`required` | -- | 
| `withClientSecret` (part of token) | `optional` | -- |  -- |`required` | -- | 
| `withDatabaseId` | -- | `required` |  `required` | `required` | -- | 
| `withDatabaseRegion` | -- | `required` |  `required` |`required` | -- | 
| `withKeyspace` | -- |  -- |  -- |`optional` | -- | 
| `withSecureConnectBundleFolder` | -- | -- |  -- | `optional` | -- | 

✅ **Step 4b:** Execute the main class `QuickstartAstra.java`

**👁️ Expected output**
```bash

```

✅ **Step 4c:** Check you can invoke each Api. Add the following utilities methods in `QuickStartAstra.java`

```java
public static void testCqlApi(AstraClient astraClient) {
  CqlSession cqlSession = astraClient.cqlSession().get();
  System.out.println("Cql Version (cql)   : " + cqlSession
    .execute("SELECT cql_version from system.local")
    .one().getString("cql_version"));
}
    
public static void testRestApi(AstraClient astraClient) {
  System.out.println("Keyspaces (rest)    : " + 
    astraClient.apiRest()
                  .keyspaceNames()
                  .collect(Collectors.toList()));
}
    
public static void testDocumentaApi(AstraClient astraClient) {
  System.out.println("Namespaces (doc)    : " + 
    astraClient.apiDocument()
                  .namespaceNames()
                  .collect(Collectors.toList()));
}
    
public static void testGraphQLApi(AstraClient astraClient) {
  System.out.println("Keyspaces (graphQL) : " + 
    astraClient.apiGraphQL().cqlSchema().keyspaces());
}
    
public static void testGrpcApi(AstraClient astraClient) {
  System.out.println("Cql Version (grpc)  : " + 
    astraClient.apiGrpc()
                  .execute("SELECT cql_version from system.local")
                  .one().getString("cql_version"));
}
```

✅ **Step 4d:** Update the `main` method accordingly:

```java
public static void main(String[] args) {
   try (AstraClient astraClient = configureAstraClient()) {
      testCqlApi(astraClient);
      testRestApi(astraClient);
      testDocumentaApi(astraClient);
      testGraphQLApi(astraClient);
      testGrpcApi(astraClient);
   }
}
```

✅ **Step 4e:** Execute the main class `QuickstartAstra.java` again

**👁️ Expected output**
```bash

```

**Congratulations:** you are ready to explore each Api leveraging the fluent api.

- [API Cql](https://github.com/datastax/astra-sdk-java/wiki/Cql-Api-Drivers)
- [API Rest](https://github.com/datastax/astra-sdk-java/wiki/Rest-API)
- [API Document](https://github.com/datastax/astra-sdk-java/wiki/Document-API)
- [API GraphQL](https://github.com/datastax/astra-sdk-java/wiki/GraphQL-API)
- [API Grpc API](https://github.com/datastax/astra-sdk-java/wiki/Grpc-Api)


