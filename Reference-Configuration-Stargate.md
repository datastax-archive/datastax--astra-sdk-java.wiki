```diff
-This page is still work in progress, please be patient. Open Issue for support
```

This page will cover the different options and configurations available to work with Stargate SDK. To get more information regarding one API in particular please refer to the proper chapter in the menu on the left.

> ℹ️ **You can download the code here 📥 [Download](https://github.com/datastax/astra-sdk-java/tree/main/docs/samples/sdk-stargate-full). To run it make sure your completed the [Prerequisites](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Stargate#1-prerequisites)**

## Table of content

1. [Architecture](#1-architecture)
2. [Understanding the stargate SDK Client](#Understanding-the-stargate-SDK-Client)
3. [Setup your project](#3-setup-your-project)
4. [Configuration](#4-configuration)

## 1. Architecture

Apache Cassandra™ is a distributed database where you can expect the clusters to have multiple datacenters (DC) and, in each one, multiple nodes. In the following sample we illustrate configurations with a 2 DC, 3 nodes each cluster as shown in the image below. The name of the nodes are the one used in the `docker-compose.yml`.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/architecture-cassandra.png?raw/true" />

ℹ️. **Informations:**
- *Not all gossiping links have been represented on the schema for clarity reason*
- *Every node has a cql Endpoint, still only `dcn1` and `dc1n2` have been mapped to the host.*
- *Color of the endpoint represent the format of the interface.*

A Stargate node is a similar to an Apache Cassandra™ node with the option `-Dcassandra.join_ring=false` as it will not store data but will join the cluster. You can use the cqlEndpoint in the same way as a Cassandra node. For the differents APIs (rest, graphql, grpc) you need a security token that you will pass through the headers. Tokens are shared across Stargate nodes with a keyspace named `data_endpoint_auth`. The token are valid for `1800` seconds by default. The replication factor of this keyspace should match the topology of your cluster (*same as you will do with a system_auth*)

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/architecture-stargate.png?raw/true" />

## 2. Understanding the stargate SDK Client

Client can stay stateless for the different api(s).The SDK will renew a token when one will be detected as outdated.Client can stay 

http
grpc
cqlSession

## 3. Configuration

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


## Start the Cluster

### 1. Start DC1

#### ✅ Step 1a: Start nodes in DC1 `dc1n1`, `dc1n2`, `dc1n3`

The seed node `dc1n1` will start first, `dc1n2` will wait for 30s and `dc1n3` for 80s for each node to bootstrap one after the other.

```bash
docker-compose up -d dc1n1 dc1n2 dc1n3
```

*Expected output*
```
Creating sdk-stargate-full_dc1n1_1 ... done
Creating sdk-stargate-full_dc1n2_1 ... done
Creating sdk-stargate-full_dc1n3_1 ... done
```

#### ✅ Step 1b: Control your containers

All containers will start right away but the nodes will follow the boostrapping sequence.

```bash
docker-compose ps
```

*Expected output*
```
          Name                         Command               State                                        Ports                                      
-----------------------------------------------------------------------------------------------------------------------------------------------------
sdk-stargate-full_dc1n1_1   docker-entrypoint.sh cassa ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 0.0.0.0:9052->9042/tcp,:::9052->9042/tcp, 9160/tcp
sdk-stargate-full_dc1n2_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp                                
sdk-stargate-full_dc1n3_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp     
```

#### ✅ Step 1c: Control your Cassandra Nodes

```bash
export dc1n1=`docker ps | grep dc1n1 | cut -b 1-12`
docker exec -it $dc1n1 nodetool status
```

*Expected output*: All nodes up (U) and normal (N), the datacenter of those first 3 nodes is `DC1`.
```
Datacenter: DC1
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.21.0.4  177.81 KiB  256          34.8%             976ad0fb-2d55-4b2c-b5d8-17a9e8ddc7f3  rack1
UN  172.21.0.3  187.74 KiB  256          33.0%             ae778688-b146-43db-a1e1-44a689eea042  rack1
UN  172.21.0.2  161.77 KiB  256          30.1%             d1d702ca-efd7-4f09-a192-4c5283cd20d1  rack1
```

#### ✅ Step 1d: Change system_auth keyspace

```bash
export dc1n1_ip=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $dc1n1)
docker exec -it $dc1n1 \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "ALTER KEYSPACE system_auth WITH REPLICATION = {'class' : 'NetworkTopologyStrategy', 'DC1' : 3};"
```

#### ✅ Step 1e: Create keyspace `data_endpoint_auth` for Stargate

```bash
docker exec -it $dc1n1_container_id \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "DROP KEYSPACE IF EXISTS data_endpoint_auth;CREATE KEYSPACE data_endpoint_auth WITH replication = {'class':'NetworkTopologyStrategy', 'DC1': '3'} AND durable_writes = true;DESCRIBE KEYSPACE data_endpoint_auth;"
```

Note that if you want to work with your cluster, you need to wotk with port `9052` for `DC1`.

### 2. Start DC2 (optional)

#### ✅ Step 2a: Start the seed and 2 nodes `dc2n1`, `dc2n2`, `dc2n3`

```bash
docker-compose up -d dc2n1 dc2n2 dc2n3
```

*Expected output*
```
Creating sdk-stargate-full_dc2n1_1 ... done
Creating sdk-stargate-full_dc2n2_1 ... done
Creating sdk-stargate-full_dc2n3_1 ... done
```

#### ✅ Step 1b: Control your containers

```bash
docker-compose ps
```

*Expected output*
```bash
          Name                         Command               State                                        Ports                                      
-----------------------------------------------------------------------------------------------------------------------------------------------------
sdk-stargate-full_dc1n1_1   docker-entrypoint.sh cassa ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 0.0.0.0:9052->9042/tcp,:::9052->9042/tcp, 9160/tcp
sdk-stargate-full_dc1n2_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp                                
sdk-stargate-full_dc1n3_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp                                
sdk-stargate-full_dc2n1_1   docker-entrypoint.sh cassa ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 0.0.0.0:9062->9042/tcp,:::9062->9042/tcp, 9160/tcp
sdk-stargate-full_dc2n2_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp                                
sdk-stargate-full_dc2n3_1   docker-entrypoint.sh /bin/ ...   Up      7000/tcp, 7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp    
```

#### ✅ Step 2c: Control your Cassandra Nodes

```bash
docker exec -it $dc1n1 nodetool status
```

*👁️  Expected output all nodes up (U) and normal (N)*
```
Datacenter: DC1
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.21.0.4  177.81 KiB  256          34.8%             976ad0fb-2d55-4b2c-b5d8-17a9e8ddc7f3  rack1
UN  172.21.0.3  187.74 KiB  256          33.0%             ae778688-b146-43db-a1e1-44a689eea042  rack1
UN  172.21.0.2  161.77 KiB  256          30.1%             d1d702ca-efd7-4f09-a192-4c5283cd20d1  rack1
Datacenter: DC2
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.21.0.5  157.31 KiB  256          33.7%             4957b5ff-4cac-4d90-b4f1-dfb1404c4908  rack1
UN  172.21.0.7  183.05 KiB  256          34.1%             f942486f-3cea-4c69-aa10-46eb430012de  rack1
UN  172.21.0.6  182.55 KiB  256          34.3%             2856108c-ac76-404e-ad6d-8818810c5b12  rack1
```

#### ✅ Step 2d: Change system_auth keyspace

```bash
docker exec -it $dc1n1 \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "ALTER KEYSPACE system_auth WITH REPLICATION = {'class' : 'NetworkTopologyStrategy', 'DC1' : 3, 'DC2' : 3};"
```

#### ✅ Step 2e: Create keyspace `data_endpoint_auth` for Stargate

```bash
docker exec -it $dc1n1 \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "ALTER KEYSPACE data_endpoint_auth WITH REPLICATION = {'class' : 'NetworkTopologyStrategy', 'DC1' : 3, 'DC2' : 3};"
```

Note that if you want to work with your cluster, you need to wotk with port `9062` for `DC1`.

### 3. Start Stargate Nodes

#### ✅ Step 3a: Start nodes for dc1

```bash
docker-compose up -d dc1s1 dc1s2
```

#### ✅ Step 3b: Start nodes for dc2

```bash
docker-compose up -d dc2s1 dc2s2
```
