This tutorial will guide through the steps to start coding with the java Astra SDK. The code is a standalone java class, the project is available [here](https://github.com/datastax/astra-sdk-java/tree/main/docs/samples/sdk-quickstart-astra). If you are interesting in local stargate you can visit the [Stargate Quickstart](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Stargate) page.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/quickstart-astra.png?raw/true" />

## Table of content

1. [Prerequisites](#1-prerequisites)
1. [Create your Astra Instance](#1-prerequisites)
2. [Create a token](#2-start-stargate)
3. [Setup your project](#3-setup-your-project)
4. [Configuration](#4-configuration)

## 1. Prerequisites

**📦 Java Development Kit (JDK) 8+**
- Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit**
- Validate your installation with

```bash
java --version
```

**📦 Apache Maven**
- Use the [reference documentation](https://maven.apache.org/install.html) to install **Apache Maven**
- Validate your installation with

```bash
mvn -version
```
## 2. Create an Astra Instance
* [Create an Astra instance](https://docs.datastax.com/en/astra/docs/creating-your-astra-database.html)

## 3. Create an Astra Token
* [Create an Astra token](https://docs.datastax.com/en/astra/docs/manage-application-tokens.html)

## 4. Setup your project

✅ **Step 4a:** Create the project `sdk-quickstart-astra` with a maven archetype:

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

✅ **Step 4b:** Import the project favorite IDE *(IntelliJ, Eclipse, netBean, VSCode...*) and replace the `pom.xml` with the XML below.

Latest Astra SDK version on : [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/)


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

✅ **Step 4c:** Delete folder `src/test/java`, we will experiment with a main class.

## 5. Configuration

✅ **Step 5a:** Initialize Astra client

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


