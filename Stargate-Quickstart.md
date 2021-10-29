This tutorial will guide through the steps to start coding with the java Stargate SDK. The purpose of the library is to ease the usage of the 5 apis exposed by the [Stargate.io](Stargate.io): *Cql, Rest, Document, GraphQL and gRPC*. You can access to the code of the project [here](#)

## Table of content

1. [Prerequisites](#Prerequisites)
2. [Start Stargate](#2-create-astra-token)
3. [Setup your project](#3-launch-gitpod)
4. [Configuration](#4-know-your-gitpod)

## 1. Prerequisites

**📦 1a Docker** : Use the [reference documentation](https://www.docker.com/products/docker-desktop) to install **Docker Desktop** in your environment and validate your installation with:

```bash
docker -v
docker run hello-world
```

**📦 JDK 8+** : Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit** in your environment and validate your installation with:

```bash
java --version
```

**📦 Apache Maven** : Use the [reference documentation](https://maven.apache.org/install.html) to install a **Apache Maven** in your environment and validate your installation with:

```bash
mvn -version
```

**📦 Curl**: The tool is probably installed already, if not check [this article](https://help.ubidots.com/en/articles/2165289-learn-how-to-install-run-curl-on-windows-macosx-linux) for help, validate your installation with:

```bash
curl --help
```

## 2. Start Stargate

> The element below have been extracted from [Stargate documentation](https://stargate.io/docs/stargate/1.0/quickstart/quick_start-rest.html
)

Stargate is a data gateway deployed between client applications and a database. In this QuickStart, you’ll be up and running on your local machine with the REST API plugin that exposes CRUD access to data stored in Cassandra tables. This image contains the Cassandra Query Language (CQL), REST, Document, GraphQL APIs, and GraphQL Playground, along with an Apache Cassandra™ 3.11 backend.

✅ **Step 1a:** Pull the docker image

```bash
docker pull stargateio/stargate-3_11:v1.0.39
```

Start the Stargate container in developer mode. Developer mode removes the need to set up a separate Cassandra instance and is meant for development and testing only.

✅ **Step 1b:** Start stargate in *development* mode.

```bash
docker run --name stargate \
  -p 8080:8080 \
  -p 8081:8081 \
  -p 8082:8082 \
  -p 127.0.0.1:9042:9042 \
  -d \
  -e CLUSTER_NAME=stargate \
  -e CLUSTER_VERSION=3.11 \
  -e DEVELOPER_MODE=true \
  stargateio/stargate-3_11:v1.0.39
```

After 30 seconds you should be able to access
- [The health URL](http://localhost:8082/health)
- [The Swagger UI ou Open Api specification](http://localhost:8082/swagger-ui/#/)
- [The graphql Playground](http://localhost:8080/playground)

## 3. Setup your project

✅ **Step 3a:** Create the project `sdk-quickstart-stargate` with the following command

```bash
mvn archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.4 \
  -DgroupId=com.datastax.tutorial \
  -DartifactId=sdk-quickstart-stargate \
  -Dversion=1.0.0-SNAPSHOT \
  -DinteractiveMode=false
```

✅ **Step 3b:** Import the project favorite IDE *(IntelliJ, Eclipse, netBean, VSCode...*) and replace the `pom.xml` with the XML code below

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.datastax.tutorial</groupId>
  <artifactId>sdk-quickstart-stargate</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <name>sdk-quickstart-stargate</name>
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>
  <dependencies>
    <dependency>
	  <groupId>com.datastax.astra</groupId>
	  <artifactId>stargate-sdk</artifactId>
	  <version>0.2.0</version>
    </dependency>
  </dependencies>
</project>
```

✅ **Step 3c:** Delete the folder `src/test/java`, we will experiment with main classes.

## 4. Configuration

✅ **Step 4a:** Initialize the Stargate client

The following code will initialize the 5 Apis. Note that the `StargateClient` is the only class you will have to work with, then you should leverage on the fluent api. As `CqlSession` is stateful you need to close it at the application shutdown. It is the same with `StargateClient` if you enable the cql api, as such the class is `Autocloseable`. There are MANY way to initialize the component presented as in the reference documentation [here](), for the quickstart we go the simplest yet using all the apis.

Open `App.java` and update the class accordingly.

```java
public static void main(String[] args) {
  try (StargateClient stargateClient = configureStargateClient()) {
  }
}
public static StargateClient configureStargateClient() {
  return StargateClient.builder()
    .withCqlContactPoints("localhost:9042")
    .withLocalDatacenter("datacenter1")
    .withAuthCredentials("cassandra", "cassandra")
    .withApiNode(new StargateNodeConfig("127.0.0.1"))
    .build();
}
```

* **Cql API:** will need contact points, localdatacenter and credentials. But if you are using the contact points no need to specified them.
* **Others Api** will need an host name, the port numbers and credentials. But if you are using the default ports no need to specified them.

Now execute the main class.

**👁️ Expected output**
```bash
INFO com.datastax.stargate.sdk.StargateClient       : Initializing [StargateClient]
INFO com.datastax.stargate.sdk.StargateClient       : + Stargate nodes #[1] in [datacenter1]
INFO com.datastax.stargate.sdk.StargateClient       : + CqlSession   :[ENABLED]
INFO com.datastax.stargate.sdk.rest.ApiDataClient   : + API Data     :[ENABLED]
INFO com.datastax.stargate.sdk.doc.ApiDocumentClient: + API Document :[ENABLED]
INFO com.datastax.stargate.sdk.gql.ApiGraphQLClient : + API GraphQL  :[ENABLED]
INFO com.datastax.stargate.sdk.grpc.ApiGrpcClient . : + API Grpc     :[ENABLED]
INFO com.datastax.stargate.sdk.StargateClient       : Closing CqlSession.
```

✅ **Step 4b:** Check apis are available

Import a few utilities methods with minimal code to test that the api is available.

```java
public static void testCqlApi(StargateClient stargateClient) {
  CqlSession cqlSession = stargateClient.cqlSession().get();
  System.out.println("Cql Version (cql)   : " + cqlSession
    .execute("SELECT cql_version from system.local")
    .one().getString("cql_version"));
}
    
public static void testRestApi(StargateClient stargateClient) {
  System.out.println("Keyspaces (rest)    : " + 
    stargateClient.apiRest()
                  .keyspaceNames()
                  .collect(Collectors.toList()));
}
    
public static void testDocumentaApi(StargateClient stargateClient) {
  System.out.println("Namespaces (doc)    : " + 
    stargateClient.apiDocument()
                  .namespaceNames()
                  .collect(Collectors.toList()));
}
    
public static void testGraphQLApi(StargateClient stargateClient) {
  System.out.println("Keyspaces (graphQL) : " + 
    stargateClient.apiGraphQL().cqlSchema().keyspaces());
}
    
public static void testGrpcApi(StargateClient stargateClient) {
  System.out.println("Cql Version (grpc)  : " + 
    stargateClient.apiGrpc()
                  .execute("SELECT cql_version from system.local")
                  .one().getString("cql_version"));
}
```

Then update the `main` method accordingly:

```java
public static void main(String[] args) {
   try (StargateClient stargateClient = configureStargateClientDefault()) {
      testCqlApi(stargateClient);
      testRestApi(stargateClient);
      testDocumentaApi(stargateClient);
      testGraphQLApi(stargateClient);
      testGrpcApi(stargateClient);
   }
}
```

Run the test

**👁️ Expected output**
```bash
INFO com.datastax.stargate.sdk.StargateClient       : Initializing [StargateClient]
INFO com.datastax.stargate.sdk.StargateClient       : + Stargate nodes #[1] in [datacenter1]
INFO com.datastax.stargate.sdk.StargateClient       : + CqlSession   :[ENABLED]
INFO com.datastax.stargate.sdk.rest.ApiDataClient   : + API Data     :[ENABLED]
INFO com.datastax.stargate.sdk.doc.ApiDocumentClient: + API Document :[ENABLED]
INFO com.datastax.stargate.sdk.gql.ApiGraphQLClient : + API GraphQL  :[ENABLED]
INFO com.datastax.stargate.sdk.grpc.ApiGrpcClient . : + API Grpc     :[ENABLED]
Cql Version (cql)   : 3.4.4
Keyspaces (rest)    : [system_distributed, system, data_endpoint_auth, system_schema, java, stargate_system, system_auth, system_traces]
Namespaces (doc)    : [system_distributed, system, data_endpoint_auth, system_schema, java, stargate_system, system_auth, system_traces]
Keyspaces (graphQL) : {"data":{"keyspaces":[{"name":"system_distributed"},{"name":"system"},{"name":"data_endpoint_auth"},{"name":"system_schema"},{"name":"java"},{"name":"stargate_system"},{"name":"system_auth"},{"name":"system_traces"}]}}
Cql Version (grpc)  : 3.4.4
INFO com.datastax.stargate.sdk.StargateClient       : Closing CqlSession.
```

With this you are set to navigate to explore about one Api or another.
- Cql API
- Rest API
- Document API
- GraphQL API
- Grpc API

