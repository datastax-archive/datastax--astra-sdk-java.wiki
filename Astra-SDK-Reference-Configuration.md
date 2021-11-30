This page will cover the different options and configurations available to work with Astra SDK. To get more information regarding one API in particular please refer to the proper chapter in the menu on the left.

In the following tutorial we expect you to already have **a database running** and **a token**. If you need to create them have a look to the [quickstart](https://github.com/datastax/astra-sdk-java/wiki/Astra-SDK-Quickstart)

## :clipboard: Table of content

1. [Architecture](#1-architecture)
2. [SDK design principles](#2-sdk-design-principles)
3. [Configuration `AstraClient`](#3-configuration-astraclient)
4. [Sample Code `AstraClient`](#4-sample-code-astraclient)
5. [Load-Balancing and Failover](#5-load-balancing-and-failover)
6. [Working with `AstraRC`](#5-load-balancing-and-failover)

## 1. Architecture

Datastax ASTRA is a the cloud platform of Datastax. It provides AstraDB and Astra Streaming services.

- **AstraDB** is a DBAAS (*database as a service*) for Apache Cassandra™. You can start and run instances with a few clicks. The platform provides the databases nodes but also [Stargate](stargate.io) nodes with the tools to use the apis (swagger and graphQL playground).  

- **Astra Streaming** is a SAAS (*software as a service*) for Apache Pulsar™. You can create tenants with a few clicks and use all components of the message broker: namespaces, topics, subscriptions, functions....

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-overview.png?raw=true" />

#### 📘 An Astra Database contains:
- One to multiple region(s).
- Each region will have 3 Cassandra nodes, 3 Stargate nodes, the CQL Console, Swagger-UI, GraphQL Playground and the **load balancer** to distribute the requests across the nodes. 

As such, with Astra, there is **no need to perform any load balancing at client side**. You can eventually perform a failover across astra regions.

## 2. SDK Design Principles

The `Astra SDK` library leverage on the Stargate SDK. As such it will reuse the same technologies for Cql, Http, gRPC, and graphQL, those are detailed [here](https://github.com/datastax/astra-sdk-java/wiki/Reference-Configuration-Stargate#2-stargate-client-design-principles). 

The `Astra SDK` adds some Http clients for the Devops Apis *(databases, organization, streaming)* reusing the same [Http Component](https://hc.apache.org/httpcomponents-client-5.1.x/index.html) but also the [`pulsar-client`](https://pulsar.apache.org/docs/en/client-libraries-java/) and [`pulsar-admin`](https://pulsar.apache.org/docs/en/admin-api-overview/) needed to interact with Astra Streaming.

<img src="https://github.com/datastax/astra-sdk-java/raw/main/docs/img/quickstart-astra.png?raw=true" />

#### 📘 Design principles

- Users need a **single class** to setup the SDK, namely `AstraClientConfig`. There will be multiple ways to load the populate this object (builders, yaml) and an extension point is provided for you to create your own.

- Users need a **single class to use** the SDK, namely `AstraClient`.

- `AstraClient` will setup and reuse `StargateClient` class. As such the configuration will have a lot of similarities. Yet the Astra configuration is expected to be simpler as load-balancing is handle for us. Also the underlying `StargateClient` should not be hidden to developers.

```java
StargateClient stargateClient = astraClient.getStargateClient();
```

- **Keep it Simple Stupid (KISS).** A fluent Api is a great way to  guide developers in the usage of the different functions available. 

```java
DatabasesClient apiDevopsDatabases = astraClient.apiDevopsDatabases();
OrganizationsClient apiDevopsOrg   = astraClient.apiDevopsOrganizations();
StreamingClient apiDevopsStreaming = astraClient.apiDevopsStreaming();
ApiDataClient apiDataRest          = astraClient.apiStargateData();
ApiDocumentClient apiDocument      = astraClient.apiStargateDocument();
ApiGraphQLClient apiGraphClient    = astraClient.apiStargateGraphQL();
ApiGrpcClient apiGrpc              = astraClient.apiStargateGrpc();
CqlSession                         = astraClient.cqlSession();
```

- Initialize only Api(s) that can be used and disable others with no errors.

```java
com.datastax.astra.sdk.config.AstraClientConfig : Initializing [AstraClient]
com.datastax.astra.sdk.AstraClient              : + API(s) Devops     [ENABLED]
com.datastax.astra.sdk.AstraClient              : + Using db with id [290eb696-c9ed-48b2-ac22-350f71baaee7] and region [us-east-1]
com.datastax.astra.sdk.AstraClient              : + Downloading bundles in: [/Users/cedricklunven/.astra]
com.datastax.astra.sdk.databases.DatabaseClient : + SecureBundle found : scb_290eb696-c9ed-48b2-ac22-350f71baaee7_us-east-1.zip
com.datastax.astra.sdk.databases.DatabaseClient : + SecureBundle found : scb_290eb696-c9ed-48b2-ac22-350f71baaee7_eu-central-1.zip
com.datastax.astra.sdk.AstraClient              : + Credentials used for Cql 'token' with ${token}
com.datastax.stargate.sdk.StargateClient        : Initializing [StargateClient]
com.datastax.stargate.sdk.StargateClient        : + Stargate nodes #[1] in [eu-central-1]
com.datastax.stargate.sdk.StargateClient        : + Stargate nodes #[1] in [us-east-1]
com.datastax.stargate.sdk.StargateClient        : + CqlSession   :[ ENABLED ]
com.datastax.stargate.sdk.rest.ApiDataClient    : + API Data     :[ ENABLED ]
com.datastax.stargate.sdk.doc.ApiDocumentClient : + API Document :[ ENABLED ]
com.datastax.stargate.sdk.gql.ApiGraphQLClient  : + API GraphQL  :[ ENABLED ]
com.datastax.stargate.sdk.grpc.ApiGrpcClient    : + API Grpc     :[ ENABLED ]
com.datastax.astra.sdk.AstraClient              : [AstraClient has been initialized.
```

- Simplify user journey. To use the `CqlSession` with Astra you need to provide a zip file with the security certificates. This is file is called the `Secure Cloud Bundle` or `SCB`. The SDK will use the devops Api to download them for the user and save them by default in `~/.astra/scb_dbid_dbregion.zip`.

## 3. Configuration `AstraClient`

In the following chapter we will describe the different parameters available for the Builder.

```java
AstraClientConfig config = AstraClient.builder();
```

### 🔽 Loading Parameters

In the builder there are 4 ways to retrieve configuration values and they will be loaded in the following order:

```bash
1. ENVIRONMENT VARIABLES
2. JAVA PROPERTIES (-DXX=YY)
3. ASTRARC (XX=YY in ~/.astrarc)
4. Explicit Configuration (builder)
```

### 📑 Parameters List

#### 📘 `ApplicationName`
*Populate application name field in CqlSession.*
```java
config.withApplicationName("appp")
```

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-lb.png?raw=true" />

## 4. Sample Code `AstraClient`

```java
public AstraClient setupAstra() {
 return AstraClient.builder()
 
 // Astra Credentials Settings
 .withClientId("my_client_id")
 .withClientSecret("my_client_secret")
 .withToken("my_token")
                
 // Astra DB instance Settings
 .withDatabaseId("my_db_id")
 .withDatabaseRegion("my_db_region")
                
 // Cql Settings
 //.withoutCqlSession()
 .withApplicationName("SampleAPP")
 .withCqlDriverOption(TypedDriverOption.CONNECTION_CONNECT_TIMEOUT, Duration.ofSeconds(10))
 .withCqlDriverOption(TypedDriverOption.CONNECTION_INIT_QUERY_TIMEOUT, Duration.ofSeconds(10))
 .withCqlDriverOption(TypedDriverOption.CONNECTION_SET_KEYSPACE_TIMEOUT, Duration.ofSeconds(10))
 .withCqlDriverOption(TypedDriverOption.CONTROL_CONNECTION_TIMEOUT, Duration.ofSeconds(10))
 .withCqlKeyspace("quickstart")
 .withCqlSessionBuilderCustomizer(new CqlSessionBuilderCustomizer() {
   /** {@inheritDoc} */
   @Override
   public void customize(CqlSessionBuilder cqlSessionBuilder) {
     cqlSessionBuilder.withClassLoader(null);
   }})
 .withCqlMetricsRegistry(myMeterMetricsRegistry)
 //.withCqlRequestTracker(null)
 .withSecureConnectBundleFolder("~/.astra")
                
 // Http Client Settings
 .withHttpRequestConfig(RequestConfig.custom()
   .setCookieSpec(StandardCookieSpec.STRICT)
   .setExpectContinueEnabled(true)
   .setConnectionRequestTimeout(Timeout.ofSeconds(5))
   .setConnectTimeout(Timeout.ofSeconds(5))
   .setTargetPreferredAuthSchemes(Arrays.asList(StandardAuthScheme.NTLM, StandardAuthScheme.DIGEST))
   .build())
  .withHttpRetryConfig(new RetryConfigBuilder()
   .retryOnAnyException()
   .withDelayBetweenTries( Duration.ofMillis(100))
   .withExponentialBackoff()
   .withMaxNumberOfTries(10)
   .build())
  .addHttpObserver("logger_light", new AnsiLoggerObserver())
  .addHttpObserver("logger_full", new AnsiLoggerObserverLight())
  .build();
}
```

## 5. Load-Balancing and Failover

#### 📘 Recommended Architectures

- AstraDB load-balancing is done for your through Kubernetes Services (ingress), you have nothing to setup. The load balancing is done **INSIDE A SINGLE REGION** to keep the latencies low. Considering another 

It is recommended to perform failover across regions/datacenters at application level with DNS based routing. Indeed if the failover is implemented at data layer we can see some spikes in the latencies (from 25ms to 150 ms in our tests on Astra).

## 6. Working with `AstraRc`

To setup the SDK you can provide values using the builder as listed above but not only you can save them locally in some configuration file (`.astrarc`).

**📘 (a) Understanding configuration file `~/.astrarc`**

This file uses the `ini` configuration formatting. A key `ASTRA_DB_APPLICATION_TOKEN` is associated to its value. Values are grouped in sections identified by a `[name]`.

*Sample File with 2 sections:*

```ini
[default]
ASTRA_DB_APPLICATION_TOKEN=AstraCS:GmSdU.....
ASTRA_DB_CLIENT_ID=GmSdUgw....
ASTRA_DB_CLIENT_SECRET=pL7QcZgN....
ASTRA_DB_ID=33a7527a-aaf9-4f9f-9758-96216efff3d5
ASTRA_DB_KEYSPACE=ks1
ASTRA_DB_REGION=eu-central-1
ASTRA_DB_SECURE_BUNDLE=

[sandbox]
ASTRA_DB_APPLICATION_TOKEN=AstraCS:GmSdU.....
ASTRA_DB_CLIENT_ID=GmSdUgw....
ASTRA_DB_CLIENT_SECRET=pL7QcZgN....
ASTRA_DB_ID=33a7527a-aaf9-4f9f-9758-96216efff3d5
ASTRA_DB_KEYSPACE=ks1
ASTRA_DB_REGION=eu-central-1
ASTRA_DB_SECURE_BUNDLE=
```

The file starts with a `[default]` section. If nothing name is provided it will be the one to load. In the SDK this file will be associated with the class `com.datastax.astra.sdk.utils.AstraRc`

**📘 (b) Generate an `~/.astrarc`**

```java
// Generate the file in default location user home (~/.astrarc) 
AstraRc.create("<your_token>");
        
// Generate the file in a defined location
AstraRc.create("<your_token>", new File("/tmp/astracrc"));
```

**📘 (c) Load an `~/.astrarc` file**

```java
// Load default file (~/.astrarc) 
AstraRc confAstraRc1 = AstraRc.load()
        
// Load a file in defined location
AstraRc confAstraRc2 = AstraRc.load("/tmp/astracrc");
```

**📘 (d) Update an `~/.astrarc` file**

```java
confAstraRc1.save("sectionName", "keyName", "keyValue");
```

## Working with environment variables

The SDK can be and will be used in Docker and Kubernetes contextes. For those you provide parameters through environment variables. The SDK is ready for that here is the list of environment variables than you can provide:

| Environment Variable  | Definition| 
|---|---|
| **STARGATE_USERNAME** | User identifier to login to Stargate |
| **STARGATE_PASSWORD** | User password to login to Stargate |
| **STARGATE_ENDPOINT_AUTH** | Authentication endpoint to get a Token |
| **STARGATE_ENDPOINT_REST** | Endpoint for Data and Document APIs |
| **STARGATE_ENDPOINT_GRAPHQL** | Endpoint for GraphQL APIs |
| **STARGATE_ENDPOINT_CQL** | Contact Point adresse ip:port |
| **STARGATE_LOCAL_DC** | Local DataCenter name |
| **STARGATE_KEYSPACE** | Keyspace selected |
| **STARGATE_ENABLE_CQL** | Even with user/[assword you can disable CQL to stay stateless |
| **ASTRA_DB_ID** | Astra database identifier |
| **ASTRA_DB_REGION** | Main region for the database|
| **ASTRA_DB_APPLICATION_TOKEN** | Your Token *AstraCS:...* |
| **ASTRA_DB_CLIENT_ID** | ClientId part of your token |
| **ASTRA_DB_CLIENT_SECRET** | ClientSecret part of your token |
| **ASTRA_DB_KEYSPACE** | Keyspace to use in ASTRA |
| **ASTRA_DB_SECURE_BUNDLE** | Location where to find the secure connect bundle |

The same variables can be provided as Java parameter using the syntax `-DKEY=VALUE`

```bash
java -jar myapp.jar -DSTARGATE_USERNAME=cassandra -DSTARGATE_PASSWORD=cassandra
```

