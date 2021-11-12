```diff
-This page is still work in progress, please be patient. Open Issue for support
```

This page will cover the different options and configurations available to work with Stargate SDK. To get more information regarding one API in particular please refer to the proper chapter in the menu on the left.

> ℹ️ **You can download the code here 📥 [Download](https://github.com/datastax/astra-sdk-java/tree/main/docs/samples/sdk-stargate-full). To run it make sure your completed the [Prerequisites](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Stargate#1-prerequisites)**

## Table of content

1. [Architecture](#1-architecture)
2. [Understanding the stargate SDK Client](#Understanding the stargate SDK Client)
3. [Setup your project](#3-setup-your-project)
4. [Configuration](#4-configuration)

## 1. Architecture

Apache Cassandra™ is a distributed database where you can expect the clusters to have multiple datacenters (DC) and, in each one, multiple nodes. In the following document we will illustrate the configurations with a 2 DC, 3 nodes each cluster as shown in the image below. In the sample code a docker-compose is provided to you.

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/architecture-cassandra.png?raw/true" />

A Stargate Node is a similar to a  n Apache Cassandra™ node with the option `-Dcassandra.join_ring=false`


Stargate NODE
Multi NODE
Multi DC
A word on Astra

## 2. Understanding the stargate SDK Client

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


## Start the full cluster

### 1. Start DC1

#### ✅ Step 1a: Start the seed and 2 nodes `dc1n1`, `dc1n2`, `dc1n3`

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
export dc1n1_container_id=`docker ps | grep dc1n1 | cut -b 1-12`
docker exec -it $dc1n1_container_id nodetool status
```

*Expected output all nodes up (U) and normal (N)*
```
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.18.0.2  75.9 KiB   256          67.8%             c6a1ac34-2da2-49bc-98f9-79b3339dbb5c  rack1
UN  172.18.0.3  70.9 KiB   256          67.0%             9b9c6468-d358-4bc5-b162-d17421623faa  rack1
UN  172.18.0.4  70.84 KiB  256          65.2%             fcb8ec40-2c34-4382-b96c-82cbb567a487  rack1
```

#### ✅ Step 1d: Export IP and containerId of your seed

Get IP of seed node and CQLSH
```
export dc1n1_ip=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $dc1n1_container_id)
echo "Seed[dc1n1]: ContainerId[$dc1n1_container_id] ip[$dc1n1_ip]"
```

#### ✅ Step 1e: Change system_auth keyspace

```bash
docker exec -it $dc1n1_container_id \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "ALTER KEYSPACE system_auth WITH REPLICATION = {'class' : 'NetworkTopologyStrategy', 'DC1' : 3};"
```

#### ✅ Step 1f: Create keyspace `data_endpoint_auth` 

```bash
docker exec -it $dc1n1_container_id \
 cqlsh $dc1n1_ip \
   -u cassandra \
   -p cassandra \
   -e "DROP KEYSPACE IF EXISTS data_endpoint_auth;CREATE KEYSPACE data_endpoint_auth WITH replication = {'class':'NetworkTopologyStrategy', 'DC1': '3'} AND durable_writes = true;DESCRIBE KEYSPACE data_endpoint_auth;"
```

### 2. Start DC2 (optional)

#### ✅ Step 2a: Start the seed and 2 nodes `dc1n1`, `dc1n2`, `dc1n3`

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

#### ✅ Step 1c: Control your Cassandra Nodes

```bash
export dc2n1_container_id=`docker ps | grep dc2n1 | cut -b 1-12`
docker exec -it $dc2n1_container_id nodetool status
```

*Expected output all nodes up (U) and normal (N)*
```
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.18.0.2  75.9 KiB   256          67.8%             c6a1ac34-2da2-49bc-98f9-79b3339dbb5c  rack1
UN  172.18.0.3  70.9 KiB   256          67.0%             9b9c6468-d358-4bc5-b162-d17421623faa  rack1
UN  172.18.0.4  70.84 KiB  256          65.2%             fcb8ec40-2c34-4382-b96c-82cbb567a487  rack1
```



