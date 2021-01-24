[![License Apache2](https://img.shields.io/hexpm/l/plug.svg)](http://www.apache.org/licenses/LICENSE-2.0)
 
## Introduction

The SDK makes it easy to call Astra services using idiomatic Java APIs. On top of the SDK the repository provide tool like a Spring Boot starter and another samples helping you starting code with ASTRA and JAVA.

Single Class for interface `AstraClient` as a builder
A class for each API exposed by Astra.

Astra use the open source data gateway [Stargate](stargate.io) to expose REST, Document and GraphQL APIs, design is done to work with both

## Installation

**Prerequisites:**

The SDK has been build with the HttpClient provided in JDK. A
You need `JDK 11.0.9+` and a dependency management too as [Maven](https://maven.apache.org/) or [Gradle](https://gradle.org/)

**Declare the maven dependency in your `pom.xml`**

```xml
<dependency>
  <groupId>com.datastax.astra</groupId>
  <artifactId>astra-sdk-java</artifactId>
  <version>${astra-sdk-java.version}</version>
</dependency>
```
Where `astra-sdk-java.version` is the version of the library you use.

**Declare the Gradle dependency in your `build.gradle`**

```yaml
dependencies {
    astra_sdk 'com.datastax.astra:astra-sdk-java:2021.1'
}
```

That's it the SDK is a single library all included. 

## 5 min Getting started

To start using the library you can either use `AstraClient` with the builder or only initiate the client you need.  With Astra client not all parameters are needed, it will depends on which API you want to use. Parameters are initialised with environment variables if they exist list is provided in the long [Initializing Astra Client](#Initializing-Astra-Client) but here we want to go fast.

We will with entity [Person](https://github.com/clun/astra-sdk-java/blob/main/astra-sdk-java/src/test/java/org/datastax/astra/dto/Person.java)

```java
// Enable every api (REST, Doc, Cql, Devops)
AstraClient astraClient = AstraClient
 .builder()
 .astraDatabaseId(dbId)          // required Rest,Doc,GraphQL,Cql when working with ASTRA
 .astraDatabaseRegion(dbRegion)  // required Rest,Doc,GraphQL,Cql when working with ASTRA
 .username(dbUser)               // required Rest,Doc,GraphQL,Cql
 .password(dbPasswd)             // required Rest,Doc,GraphQL,Cql
 .clientId(clientId)             // required for devops API (only available for Astra)
 .clientName(clientName)         // required for devops API (only available for Astra)
 .clientSecret(clientSecret)     // required for devops API (only available for Astra)
 .build();

// Using the DOCUMENT API
ApiDocumentClient apiDocClient = astraClient.apiDocument();

// Let's Create a namespace if needed 
if (!apiDocClient.namespace("five_min_namespace").exist()) {
  // apiDocClient.namespace("five_min_namespace").create();
  // We use the devops API with higher privileges
  astraClient.apiDevops().createNamespace(dbId, "five_min_namespace");
}

// Create a collection in the Namespace
if (!apiDocClient.namespace("five_min_namespace").collection("person").exist()) {
   apiDocClient.namespace("five_min_namespace")
               .collection("person")
               .create();
}

// Insert a new Person and let system generate id
String johnId = apiDocClient.namespace("five_min_namespace")
               .collection("person")
               .save(new Person("John", "Doe", 20, new Address("Paris", 75000)));

// Insert a new Person and enforce document identifier
apiDocClient.namespace("five_min_namespace")
            .collection("person")
            .document("my-special-id")
            .save(new Person("John", "Doe", 20, new Address("Paris", 75000)));

```

## Initializing Astra Client


