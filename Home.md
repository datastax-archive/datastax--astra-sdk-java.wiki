[![License Apache2](https://img.shields.io/hexpm/l/plug.svg)](http://www.apache.org/licenses/LICENSE-2.0)
 
## Overview

The SDK makes it easy to call Stargate and/or Astra services using idiomatic Java APIs. On top of the SDK the repository provides a Spring Boot starter to ease integration with Spring Application.

![](https://github.com/datastax/astra-sdk-java/blob/main/docs/img/sdk-overview.png?raw/true)

## Installation

You need `JDK 11.0.9+` and a dependency management tool such as [Maven](https://maven.apache.org/) or [Gradle](https://gradle.org/). *(The SDK has been build with the HttpClient provided in JDK 11)* It is a single library providing support for the 5 API(s) listed above. Please change the `sdk-version` with the latest version.

**Maven dependency in `pom.xml`**

```xml
<dependency>
  <groupId>com.datastax.astra</groupId>
  <artifactId>astra-sdk-java</artifactId>
  <version>${sdk-version}</version>
</dependency>
```

**Gradle dependency in `build.gradle`**

```yaml
dependencies {
    astra_sdk 'com.datastax.astra:astra-sdk-java:${sdk-version}'
}
```

## Initialising the SDK with Astra

### a. Setup Astra Instance

To use Astra you need an Astra account and credentials with Astra Token. Then, based on the values you provided the underlying Apis will be enable or not.

Please follow those 2 tutorials to setup your instance
* [Create an Astra instance](https://docs.datastax.com/en/astra/docs/creating-your-astra-database.html)
* [Create an Astra token](https://docs.datastax.com/en/astra/docs/manage-application-tokens.html)

### b. Sample Code

```java
AstraClient client = AstraClient.builder()
 .appToken("AstraCS:......").              // App Token will be used as ApiKey for Devops, Docs and REST Api.
 .databaseId("astra_cluster_id").          // Unique identifier for your instance
 .cloudProviderRegion("astra_db_region")   // Cloud Provider region picked for you instance

 // (For CqlSession only)
 .clientId("TWRvjlcrgfZYfhcxGZhUlAAA")     // Will be used as your username
 .clientSecret("7xKSrZPLbWxDJ0WXyj..")     // Will be used as your password
 .keyspace("ks1")                          // (optional) Set your keyspace
 .secureConnectBundle("/tmp/sec.zip").     // (optional) if not provided download in ~/.astra
 .build();
```

### c. Overview of parameters in the builder

| Param Name  | Devops API | REST.Document API | CqlSession API
|---|---|---|---|
| application Token | `required` | -- | -- |
| databaseId | -- | `required` |  `required` |
| database Cloud Region | -- | `required` | `required` |
| client Id (part of token) | `optional` |  -- | `required` |
| client Secret (part of token) | `optional` | -- | `required` |
| Keyspace | -- |  -- | `optional` |
| Secure Connect Bundle | -- | -- | `optional` |


## Initialising the SDK with Local Stargate

Astra is not required to work with the SDK. A standalone installation of Stargate expose the Rest/Document/Graph Apis and the `CqlSession`. 

### a. Setup Stargate

Instead of a token you will use a `user` and a `password` and will authenticated against a dedicated `authenticationUrl`. Make sure to create a user at Cassandra level and enable RBAC

### b. Sample Code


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

### c. Overview of parameters in the builder

| Param Name  | REST.Document API | GraphQL API | CqlSession API |
|---|---|---|---|
| username | `required` | `required` | `required` |
| password | `required` | `required` |  `required` |
| Authentication endpoint | `required` | `required` | `required` |
| Rest Api endpoint | `required` | -- | -- |
| GraphQL Api endpoint | -- | `required` | -- |
| Contact Points | -- | -- | `required` |
| Local DataCenter Name | -- | -- | `required` |
| keyspace | -- |  -- | `optional` |


**🖥️ Talk is cheap, show me the code:**

```java

// -------------------------------------------------------------
// Get values from config
// -------------------------------------------------------------
String dbId         = "1111111-1111-1111-1111-111111111111";
String dbRegion     = "europe-west1";
String username     = "astraUser"
String password     = "astraPassword1";
String clientId     = "2222222-2222-2222-2222-22222222222";
String clientName   = "cedric.lunven@datastax.com";
String clientSecret = "3333333-3333-3333-3333-333333333333";

// -------------------------------------------------------------
// Init AstraClient
// -------------------------------------------------------------

// -------------------------------------------------------------
// Working with the Document API (namespace/collection/document)
// -------------------------------------------------------------
ApiDocumentClient apiDocClient = astraClient.apiDocument();
String workingNamespace = "five_min_namespace";
String workingCollection = "person";

// DOC1. Create Namespace
if (!apiDocClient.namespace(workingNamespace).exist()) {
  // apiDocClient.namespace(workingNamespace).create();
  // We use the devops API with higher privileges
  astraClient.apiDevops().createNamespace(dbId, workingNamespace);
}

// DOC2. Create a collection
if (!apiDocClient.namespace(workingNamespace)
                 .collection(workingCollection)
                 .exist()) {
   apiDocClient.namespace(workingNamespace)
               .collection(workingCollection)
               .create();
}

/* 
 * Note that I can avoid keep repeating 
 * apiDocClient.namespace(workingNamespace)
 *             .collection(workingCollection)
 */
CollectionClient personCollect = 
   apiDocClient.namespace(workingNamespace)
               .collection(workingCollection);

// DOC3. Create a document Insert a Person and system generates id
String johnId = personCollect
               .save(new Person("John", "Doe", 20, new Address("Paris", 75000)));

// DOC4. Upsert a document by providing id
personCollect.document("saradoe")
             .save(new Person("Sara", "Doe", 20, new Address("Paris", 75000)));

// DOC5. Find all (notice that everything is paged)
ResultListPage<Person> results = personCollect
    .findAll(Person.class);

// DOC6. Search: Find with a where Clause
ResultListPage<Person> results = personCollect.search(QueryDocument.builder()
                .where("lastname").isEqualsTo("Doe").build(), Person.class);

// -------------------------------------------------------------
// Working with the Devops API
// -------------------------------------------------------------

ApiDevopsClient apiDevops = astraClient.apiDevops();
Stream<AstraDatabaseInfos> dbs = apiDevops.databases();
Optional<AstraDatabaseInfos > dbInfo = apiDevops.findDatabaseById(dbId);

// -------------------------------------------------------------
// Working with the Rest API (keyspace/table/record)
// -------------------------------------------------------------
ApiRestClient apiRest = astraClient.apiRest();

// -------------------------------------------------------------
// Working with the Cql API (CqlSession)
// -------------------------------------------------------------
ApiCqlClient apiCql = astraClient.apiCql();

```

## Initializing Astra Client

### Overview

[Astra](https://docs.astra.datastax.com/docs/connecting-to-database
) use the open source data gateway [Stargate](stargate.io) to expose REST, Document and GraphQL APIs, design is done to work with both. Depending on which API we want to use and if we use Astra or Stargate required parameters are not the same. 

*Parameters required in Astra for each API*
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astra-apis.png?raw=true)

*Parameters required in Stargate for each API*
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/stargate-apis.png?raw=true)

### Settings

Philosophy of the SDK is either  to use `AstraClient`and fill the parameters you need to work with the API you need or instanciate the sub client you need.

![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astraclient.png?raw=true)

*Illustration to use either `AstraClient` facade or sub clients.*
```java
// Use AstraClient
AstraClient astraClient = AstraClient.builder()
                .astraDatabaseId(dbId)
                .astraDatabaseRegion(dbRegion)
                .username(dbUser)
                .password(dbPasswd)
                .build();
ApiDocumentClient apiDocClient1 = astraClient.apiDocument();

// Create subclient direct
ApiDocumentClient apiDocClient2 = 
  new ApiDocumentClient(dbId, dbRegion, dbUser, dbPasswd);
```

**🖥️ Expected Output:**
```
- Initializing Client: BaseUrl=https://e92195f2-159f-492e-9777-3dadda3ff1a3-europe-west1.apps.astra.datastax.com/api/rest, username=todouser,passwordLenght=13
- Successfully Authenticated, token will live for 300 second(s).
```

---
**📘 astraDatabaseId**: It is the default identifier of a database hosted in Astra.

- Used only when working with Astra
- Mandatory to work with Doc, Rest or GraphQL APIS.
- Environment Variable lookup for initial value `ASTRA_DB_ID`
- Sample Use
```java
AstraClient.builder().astraDatabaseId("1111111-1111-1111-1111-111111111111");
```
- Property found on the summary page
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astra-summary.png?raw=true)

---
**📘 astraDatabaseRegion**: It is the default identifier of a database hosted in Astra
- Used only when working with Astra
- Mandatory to work with Doc, Rest or GraphQL APIS.
- Environment Variable lookup for initial value `ASTRA_DB_REGION`
- Sample Use
```java
AstraClient.builder().astraDatabaseRegion("europe-west-1");
```
- Property found on the summary page
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astra-summary.png?raw=true)

---
**📘 baseUrl**: It is the endpoint for Apis when working with Stargate
- Used only when working with **Stargate**
- Mandatory to work with Doc, Rest or GraphQL APIS.
- Environment Variable lookup for initial value `STARGATE_BASE_URL`
- Sample Use
```java
AstraClient.builder().baseUrl("http://localhost:8082/api");
```

```diff
!If you provide `baseUrl` but also `astraDatabaseId` and 
!`astraDatabaseId` the client will use `baseUrl`.
```
---
**📘 username**: It is the... username
- Used both for **Stargate** and **Astra**
- Mandatory to work with Doc, Rest or GraphQL APIS.
- Environment Variable lookup for initial value `STARGATE_USERNAME`, then if not found, `ASTRA_DB_USERNAME`
- Sample Use
```java
AstraClient.builder().username("astraUser");
```
---
**📘 password**: It is the... password
- Used both for **Stargate** and **Astra**
- Mandatory to work with Doc, Rest or GraphQL APIS.
- Environment Variable lookup for initial value `STARGATE_PASSWORD` then, if not found, `ASTRA_DB_PASSWORD`
- Sample Use
```java
AstraClient.builder().password("astraPassword1");
```

---
**📘 clientId**: is part of a service Account and stands as an unique identifier for the client.
- Used only when working with **Astra**
- Mandatory to work with Devops API.
- Environment Variable lookup for initial value `ASTRA_CLIENT_ID`
- Sample Use
```java
AstraClient.builder().clientId("1111111-1111-1111-11111111111");
```
- Property found on the Security Account page, use the ellipsis to copy the JSON.

*Go to Security Account page using the drop down*
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astra-securityaccount-1.png?raw=true)

*Scroll and pick your credentials with the ellipsis*
![](https://github.com/datastax/astra-sdk-java/blob/main/zzz/img/astra-securityaccount-2.png?raw=true)

---
**📘 clientName**: is part of a service Account and stands as client email.
- Used only when working with **Astra**
- Mandatory to work with Devops API.
- Environment Variable lookup for initial value `ASTRA_CLIENT_NAME`
- Sample Use
```java
AstraClient.builder().clientName("cedrick@datastax.com");
```
---
**📘 clientSecret**: is part of a service Account and is used as a key to authenticate.
- Used only when working with **Astra**
- Mandatory to work with Devops API.
- Environment Variable lookup for initial value `ASTRA_CLIENT_SECRET`
- Sample Use
```java
AstraClient.builder().clientSecret("1111111-1111-1111-11111111111");
```

---
**📘 contactPoints**: is used to work with Drivers (cql API)
- Used only when working with **Stargate**
- Mandatory to work with Driver API.
- Environment Variable lookup for initial value `CONTACT_POINTS`
- Sample Use
```java
AstraClient.builder().addContactPoint("127.0.0.1", 9042);
```

---
**📘 driverConfigFile**: is used to work with Drivers (cql API)
- Used both for  **Stargate** and **Astra**
- Mandatory to work with Driver API.
- Environment Variable lookup for initial value `DRIVER_CONFIG_FILE`
- Sample Use
```java
AstraClient.builder().driverConfigFile("/tmp/application.conf");
```

---
**📘 secureConnectBundle**: is used to work with Drivers (cql API). NOt that this file can be downloaded with the DevopsAPI.
- Used only when working with **Astra**
- Mandatory to work with Driver API.
- Environment Variable lookup for initial value `ASTRA_SECURE_BUNDLE`
- Sample Use
```java
AstraClient.builder().secureConnectBundle("/tmp/mybundle.zip");
```

### What's NEXT?

* [How to use Document API](https://github.com/datastax/astra-sdk-java/wiki/Document-API)
* [How to use Rest API ?](https://github.com/datastax/astra-sdk-java/wiki/Rest-API)
* [How to use Devops API ?](https://github.com/datastax/astra-sdk-java/wiki/Devops-API)
* [How to use Cql API ?](https://github.com/datastax/astra-sdk-java/wiki/Cql-Api_drivers)
* [How to use GraphQL API ?](https://github.com/datastax/astra-sdk-java/wiki/GraphQL-API)


**How do you want to connect?**
| Options  | Description
|---|---|
|I don't want to create a schema. Just let me get started.|	Use schemaless JSON Documents with the [Document API](/Astra-Document-API)|
|I want to start using my database now with APIs.|	Use the [REST API]() or [GraphQL API]() to begin interacting with your database.|
|I have an application and want to use the DataStax drivers.	| Use the [CQL API](#) leveraging DataStax drivers to manage database connections for your application.|
|I want to operate Astra, work with my instances.| Use the [Devops API](#) |

For any choice you will see that you only need to setup the class `AstraClient` with a builder and you are good to go.



