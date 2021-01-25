## Before Starting

Astra and Stargate bring great innovation by allowing Apache Cassandra to store Documents like a document-oriented noSQL database. To cope with Cassandra data model constraints the [document shredding](https://stargate.io/2020/10/19/the-stargate-cassandra-documents-api.html) function has been used.

As a Java developer you want to work with objects (entities) and let the SDK interact with the API performing operations you need *Create, Read, Update, Delete and search*.

## Client Initialisation

The class to work with document API is `ApiDocumentClient`. You can create it in the following ways:

**📘 With AstraClient**
```java
ApiDocumentClient apiDocClientAstra1 = AstraClient.builder()
 .astraDatabaseId(dbId).astraDatabaseRegion(dbRegion)
 .username(dbUser)
 .password(dbPasswd)
 .build().apiDocument();

ApiDocumentClient apiDocClientStargate1 = AstraClient.builder()
 .baseUrl(url)
 .username(dbUser)
 .password(dbPasswd)
 .build().apiDocument();
```

**📘 With constructor**
```java
ApiDocumentClient apiDocClientAstra2 = 
    new ApiDocumentClient(dbId, dbRegion, username, password);

ApiDocumentClient apiDocClientStargate2 = 
    new ApiDocumentClient(baseUrl, username, password);
```

From now in other sample we will use variable `apiDocClient`.

You can use [this class](https://github.com/clun/astra-sdk-java/blob/main/astra-sdk-java/src/test/java/org/datastax/astra/ApiDocumentTest.java) as reference for the code.

## Working with namespaces

**✅ Lists available Namespaces**
```java
Stream<Namespace> namespaces = apiDocClient.namespaces();
```

**✅ Find namespace by its id**
```java
Stream<Namespace> namespaces = apiDocClient.namespaces();
```

**✅ Check namespace exists**
```java
apiDocClient.namespace("ns1").exist();
```

**✅ Create a new namespace**
```java
DataCenter dc1 = new DataCenter("dc-1", 1);
apiDocClient.namespace("ns1").create(dc1);
```

*This operation required elevated privilege in Astra but works in Stargate. To create a namespace in Astra you can also use the DevopsAPI.*

**✅ Delete**
```java
apiDocClient.namespace("ns1").delete();
```

*This operation required elevated privilege in Astra but works in Stargate. To delete a namespace in Astra you can also use the DevopsAPI.*

**ℹ️ Tips**

You can simply the code by assigning `apiDocClient.namespace("ns1")` to a variable;
```java
NamespaceClient nsClient = apiDocClient.namespace("ns1");
nsClient.exist();
nsClient.delete();
nsClient.find();
//...
```

## Working with Collections

