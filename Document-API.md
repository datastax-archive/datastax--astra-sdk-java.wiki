Astra and Stargate bring great innovation by allowing Apache Cassandra to store Documents like a document-oriented noSQL database. To cope with Cassandra data model constraints the [document shredding](https://stargate.io/2020/10/19/the-stargate-cassandra-documents-api.html) function has been used.

As a Java developer you want to work with objects (entities) and let the SDK interact with the API performing operations you need *Create, Read, Update, Delete and search*.

## ApiDocumentClient Initialization

> `AstraClient` and `Stargate` initializations have been detailed on the [Home](https://github.com/datastax/astra-sdk-java/wiki) page. Moving forward the sample code will reuse those classes but do not initialized them.

Class [`ApiDocumentClient`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/doc/ApiDocumentClient.java) is the core class to work with document. There are multiple ways to retrieve or initialize it.

```java
// Option1. Given an astraClient
ApiDocumentClient client1 = astraClient.apiStargateDocument();
ApiDocumentClient client2 = client.getStargateClient().apiDocument()

// Option 2. Given a StargateClient
ApiDocumentClient client3 = stargateClient.apiDocument();

// Option 3. Constructors
ApiDocumentClient client4_Astra    = new ApiDocumentClient("http://api_endpoint", "apiToken");
ApiDocumentClient client5_Stargate = new ApiDocumentClient("http://api_endpoint", 
  new TokenProviderDefault("username", "password", "http://auth_endpoint");
```

From now, in another samples, we will use the variable name `apiDocClient` as our working instance of `ApiDocumentClient`

## Working with namespaces

> [This class](https://github.com/datastax/astra-sdk-java/blob/main/astra-sdk/src/test/java/com/datastax/astra/sdk/stargate/DocumentApiIntegrationTest.java) is the main unit test for this API and could be use as reference code

#### ✅.   Lists available Namespaces Names

```java
Stream<String> namespaces = apiDocClient.namespaceNames();
```

#### ✅. Lists available Namespaces

> Related endpoint documentation can be found [here](https://docs.datastax.com/en/astra/docs/_attachments/docv2.html#operation/getAllNamespaces)

```java
Stream<Namespace> namespaces = apiDocClient.namespaces();
```

#### ✅. Find namespace by its id

> Related endpoint documentation can be found [here](https://docs.datastax.com/en/astra/docs/_attachments/docv2.html#operation/getNamespace)

```java
Optional<Namespace> ns1 = apiDocClient.namespace("ns1").find();
```

#### ✅. Test if namespace exists

```java
apiDocClient.namespace("ns1").exist();
```

#### ✅. Create a new namespace

> 🚨 *As of Today, the Namespace and Keyspace creations in ASTRA are available only at the DevOps API level.*

```java
// Create a namespace with a single DC dc-1
DataCenter dc1 = new DataCenter("dc-1", 1);
apiDocClient.namespace("ns1").create(dc1);

// Create a namespace providing only the replication factor
apiDocClient.namespace("ns1").createSimple(3);
```

#### ✅. Delete a namespace

> 🚨 *As of today the namespace / keyspace creations are not available in ASTRA*

```java
apiDocClient.namespace("ns1").delete();
```

**ℹ️ Tips**

You can simplify the code by assigning `apiDocClient.namespace("ns1")` to a `NamespaceClient` variable as shown below:

```java
NamespaceClient ns1Client = astraClient.apiStargateDocument().namespace("ns1");
        
// Create if not exist
if (!ns1Client.exist()) {
  ns1Client.createSimple(3);
}
        
// Show datacenters where it lives
ns1Client.find().get().getDatacenters()
         .stream().map(DataCenter::getName)
         .forEach(System.out::println); 
        
// Delete 
ns1Client.delete();
```

## Working with Collections

> The related [Api Documentation is available here](https://docs.datastax.com/en/astra/docs/_attachments/docv2.html#tag/Documents)

#### ✅. Lists available Collection in namespace

```java
// We can create a local variable to shorten the code.
NamespaceClient ns1Client = apiDocClient.namespace("ns1");
Stream<String> colNames   = ns1Client.collectionNames();
```

#### ✅. Check if collection exists

```java
CollectionClient col1Client = apiDocClient.namespace("ns1").collection("col1");
boolean colExist = col1Client.exist();
```

#### ✅. Retrieve a collection from its name

```java
Optional<CollectionDefinition> = apiDocClient.namespace("ns1").collection("col1").find();
```

#### ✅. Create an empty collection 

```java
apiDocClient.namespace("ns1").collection("col1").create();
```

#### ✅. Delete a collection

```java
apiDocClient.namespace("ns1").collection("col1").delete();
```

**ℹ️ Tips**

You can simplify the code by assigning `apiDocClient.namespace("ns1").collection("col1")` to a variable `CollectionClient`

```java
CollectionClient colClient = apiDocClient.namespace("ns1").collection("col1");
colClient.exist();
//...
```

## Working with Documents

#### 📘. About `Document`

In Stargate document Api, documents are retrieved with a Json payload and an unique identifier (UUID).

```json
{
  "pageState": "JGQzYWIxZDZjLTA5YTYtNGY2YS05NTQ5LTk0YjQzOWE0NjY4MADwf_____B_____",
  "data": {
    "9e14db1c-0a05-47d2-9f27-df881f7f37ab": { "p1": "v1", "p2": "v2"},
    "9e14db1c-0a05-47d2-9f27-df881f7f37ac": { "p1": "v11", "p2": "v21"},
    "9e14db1c-0a05-47d2-9f27-df881f7f37ad": { "p1": "v12", "p2": "v22"},
   }
```

The SDK provides class [`Document`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/doc/Document.java) as a wrapper to give you both the id and the payload.

```java
public class Document<T> {
    private final String documentId;
    private final T document;
}
```

#### 📘. About Object Mapping

The payload the `Document` can be marshalled/deserialized as beans you want or let unchanged Json for you to implement the parsing strategy. We will illustrate this in the sample codes. In the following we consider than the `CollectionClient`, *colClient*, has been initialized as shown above.
          
#### ✅. Search Documents in a collection (without Paging)

The document Api allows to search on any fields in the document. A where clause is expected. In the rest API the parameter looks like: `{"age": {"$gte":30},"lastname": {"$eq":"PersonAstra2"}}` in the SDK dedicated queries and builders are provided for full scan or paged searches [`Query`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/doc/domain/Query.java) and [`PageableQuery`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/doc/domain/PageableQuery.java) respectively.

> 🚨 Those operations can be slow. Every query to the Document API is paged. All methods `findAll` will exhaust the pages one after this other under the hood.

```java

// Building query {"age": {"$gte":30},"lastname": {"$eq":"PersonAstra2"}} 
SearchDocumentQuery query = SearchDocumentQuery.builder()
                    .where("age").isGreaterOrEqualsThan(30)      // First filter to use where() 
                    .and("lastname").isEqualsTo("PersonAstra2")  // Any extra filter to use and()
                    .withPageSize(10)                            // Default and max pageSize are 20
                    .build();

// Retrieve PAGE 1
DocumentResultPage<Person> currentPage = colPersonClient.findPage(query,  Person.class);

// Retrieve PAGE 2 (if any)
if (currentPage.getPageState().isPresent()) {
  query.setPageState(currentPage.getPageState().get());
}
DocumentResultPage<Person> nextPage = colPersonClient.findPage(query,  Person.class);

// Retrieve all documents in one call (with warning in RED ABOVE)
Stream<Person> allPersons = colPersonClient.findAll(query, Person.class)
```



Here the class definitions for beans used in the samples.

```java
public class Person {
  private String firstname;
  private String lastname;
  private int age;
  private List<String> countries;
  private Address address;
  //constructor..getters..setters
}
public class Address {
  private String city;
  private int zipCode;
}
```

 PageableQuery query = PageableQuery.builder()
                    .selectAll()
                    .where("firstName").isEqualsTo("John")
                    .and("lastName").isEqualsTo("Connor")
                    .pageSize(3)
                    .build();
            
            Page<Document<String>> pageOfRecords = cp.findPage(query);

```java
Stream<ApiDocument<Person>> colPersonClient.findAll(Person.class);
```

#### ✅. Retrieve all Documents


#### ✅.  Retrieve Documents with Paging

Classes [`ResultPage`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/core/ResultPage.java) and its specialization [`DocumentResultPage`](https://github.com/datastax/astra-sdk-java/blob/main/stargate-sdk/src/main/java/com/datastax/stargate/sdk/doc/domain/DocumentResultPage.java) will be used to hold the paged results.

```java
public class ResultPage<R> {
  private final int pageSize;
  private final String pageState;
  private final List< R > results;
}

public class DocumentResultPage< DOC > extends ResultPage<ApiDocument<DOC>> {}
```

**Retrieving pages with no search criteria**

```java
// Retrieve the first 10 items (page 1 as no pagingState provided)
DocumentResultPage<Person> page1 = colPersonClient.findPage(Person.class, 10);

// Retrieve the next 10 items (page 2 using pageState returned for page1)
DocumentResultPage<Person> page2 = colPersonClient.findPage(Person.class, 10, page1.getPageState());
```



#### ✅. Get a document by id

```java
// doc1 is the document Id in the collection
boolean docExist = colPersonClient.document("doc1").exist();

// Find returns an optional
Optional<Person> p = colPersonClient.document("doc1").find(Person.class);
```

#### ✅.   Create a new document with no id

```java
// Define an object
Person john = new Person("John", "Doe", 20, new Address("Paris", 75000));

// As no id has been provided, the API will create a UUID and returned it to you 
String docId = colPersonClient.createNewDocument(john);
```

#### ✅.   Upsert a document enforcing the id

```java
// Define an object
Person john2 = new Person("John", "Doe", 20, new Address("Paris", 75000));

// Now the id is provided (myId) and we can upsert
String docId = colPersonClient.document("myId").upsert(john2, Person.class);
```

#### ✅.  Delete a Document from its id

```java
colPersonClient.document("myId").delete();
```
#### ✅.  Count Documents

> 🚨 This operation can be slow. Every query to the API os paged. The method will fetch pages (limited the payloads size as much as possible) as long as they are and finally count the results.

```java
int docNum = colPersonClient.count();
```


#### ✅.  Find part of a documents

The document API allows to work with nested structure in document. You are asked to provide the path in the URL

```
http://{doc-api-endpoint}/namespaces/{namespace-id}/collections/{collection-id}/{document-id}/{document-path}
```

Given a Json DOCUMENT with UUID `e8c5021b-2c91-4015-aec6-14a16e449818` :

```json
{ 
  "age": 25,
  "firstname": "PersonAstra5",
  "lastname": "PersonAstra1",
  "address": {
    "city": "Paris",
    "zipCode": 75000
   },
}
```

You can retrieve the zipCode with:
`http://{doc-api-endpoint}/namespaces/ns1/collections/person/e8c5021b-2c91-4015-aec6-14a16e449818/address/zipCode`

The SDK provide some utility methods to work with this as well:

```java
// Retrieve an object and marshall
Optional<Address> address = colPersonClient
   .document("e8c5021b-2c91-4015-aec6-14a16e449818")
   .findSubDocument("address", Address.class);
        
// Retrieve a scalar deeper in the tree
Optional<Integer> zipcode = colPersonClient
  .document("e8c5021b-2c91-4015-aec6-14a16e449818")
  .findSubDocument("address/zipCode", Integer.class);
```

#### ✅.  Update a sub document

```java
// Update an existing attribute of the JSON
colPersonClient.document("e8c5021b-2c91-4015-aec6-14a16e449818")
               .updateSubDocument("address", new Address("city2", 8000));

// Create a new attribute in the document
colPersonClient.document("e8c5021b-2c91-4015-aec6-14a16e449818")
               .updateSubDocument("secondAddress", new Address("city2", 8000));
```

#### ✅.  Delete part of a documents

```java
colPersonClient.document("e8c5021b-2c91-4015-aec6-14a16e449818")
               .deleteSubDocument("secondAddress");
```

## Document Repository

#### 📘.  `StargateDocumentRepository` overview

If you have work with [Spring Data](https://docs.spring.io/spring-data/data-commons/docs/1.6.1.RELEASE/reference/html/repositories.html) or [Active Record](https://guides.rubyonrails.org/active_record_basics.html) before you might already know what the repository are. Those are classes that provides you CRUD (create, read, update, delete) operations without you having to code anything.

Here this is not different, if you provide an object for a collection this is what is available for you

```java
public interface StargateDocumentRepository <DOC> {
   
   // Create
   String insert(DOC p);
   void insert(String docId, DOC doc);
   
   // Read unitary
   boolean exists(String docId);
   Optional<DOC> find(String docId);

   // Read records
   int count();
   DocumentResultPage<DOC> findPage();
   DocumentResultPage<DOC> findPage(SearchDocumentQuery query) ;
   Stream<ApiDocument<DOC>> findAll();
   Stream<ApiDocument<DOC>> findAll(SearchDocumentQuery query);

  // Update
  void save(String docId, DOC doc);

  // Delete
  void delete(String docId);
}
```

#### ✅.  Initialization of repository

```java
// Initialization (from namespaceClients)
NamespaceClient ns1Client = astraClient.apiStargateDocument().namespace("ns1");
StargateDocumentRepository<Person> personRepository1 = 
  new StargateDocumentRepository<Person>(ns1Client, Person.class);
```

**Points to note:**
* No collection name is provided here. By default the SDK will use the class name in lower case (here `person`)
* If you want to override the collection name you can annotate your bean `Person` with `@Collection("my_collection_name")`

```java
// Initialization from CollectionClient, no ambiguity on collection name
CollectionClient colPersonClient = astraClient.apiStargateDocument()
 .namespace("ns1").collection("person");
StargateDocumentRepository<Person> personRepository2 = 
  new StargateDocumentRepository<Person>(colPersonClient, Person.class);
```

#### ✅.  CRUD

We assume that the repository has been initialized as describe above and name `personRepo`.

```java
if (!personRepo.exists("Cedrick")) {
  personRepo.save("Cedrick", new Person("Cedrick", "Lunven", new Address()));
}

// Yeah
personRepository.findAll()                     // Stream<ApiDocument<Person>>      
                .map(ApiDocument::getDocument) // Stream<Person>      
                .map(PersonRepo::getFirstname) // Stream<String>
                .forEach(System.out::println);
```

