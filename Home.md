[![License Apache2](https://img.shields.io/hexpm/l/plug.svg)](http://www.apache.org/licenses/LICENSE-2.0)
 
## Introduction

The SDK makes it easy to call Astra services using idiomatic Java APIs. On top of the SDK the repository provide tool like a Spring Boot starter and another samples helping you starting code with ASTRA and JAVA.

Single Class for interface `AstraClient` as a builder
A class for each API exposed by Astra.

Astra use the open source data gateway [Stargate](stargate.io) to expose REST, Document and GraphQL APIs, design is done to work with both

## Installation

JDK 11.0.9+

```xml
<dependency>
  <groupId>com.datastax.astra</groupId>
  <artifactId>astra-sdk-java</artifactId>
  <version>${astra-sdk-java.version}</version>
</dependency>
```
Where `astra-sdk-java.version`

## 5 min Getting started

```java
AstraClient astraClient = AstraClient
 .builder()
 .astraDatabaseId(dbId)          // required Rest,Doc,GraphQL,Cql when working with ASTRA
 .astraDatabaseRegion(dbRegion)  // required Rest,Doc,GraphQL,Cql when working with ASTRA
 .baseURL(baseUrl)             // required Rest,Doc,GraphQL,Cql when working with STARGATE
 .username(dbUser)               // required Rest,Doc,GraphQL,Cql
 .password(dbPasswd)             // required Rest,Doc,GraphQL,Cql
 .clientId(clientId)             // required for devops API (only available for Astra)
 .clientName(clientName)         // required for devops API (only available for Astra)
 .clientSecret(clientSecret)     // required for devops API (only available for Astra)
 .applicationConfigFile(conf)    // Used for Cql API (Optional)
 .addContactPoint(conf)          // Used for Cql API when NOT using Astra
 .secureConnectBundle(conf)      // Used for Cql API when using Astra (can be downlowd with devops API)
 .build();
```

