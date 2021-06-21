# Spring Integration

This page will guide you to set up `Astra SDK` to work with Spring components.

## Integration with Spring Boot

A spring boot starter is available for you. Based on the configuration found in `application.yaml` the `AstraClient` and `StargateClient` beans will be initialized.

Note that the embedded Datastax drivers will also load an optional `application.conf` file available to add some fine-grained configuration.

**📘 Add the starter to your Spring boot project**

```xml
<dependency>
 <groupId>com.datastax.astra</groupId>
 <artifactId>astra-spring-boot-starter</artifactId>
 <version>${astra-starter.version}</version>
</dependency>
```

**📘 Setup `AstraClient` in `application.yaml`**

```yaml
astra:
  client-id: your_client_id
  client-secret: your_client_secret
  application-token: AstraCS:tvfde....
  cloud-region: your_cloud region
  database-id: your_db_id
  keyspace: your_keyspace
```

**📘 You can now access the `AstraClient` everywhere with `@Autorwired`**

```java
@SpringBootTest
public class SampleUsageTest { 

    @Autowired
    private AstraClient astraClient;
    
    @Test
    public void shoud_list_databases() {
        astraClient.apiDevopsDatabases().databasesNonTerminated().forEach(db-> {
            System.out.println("Database " + db.getId() + " is " + db.getStatus());
            System.out.println("- Dbname:" + db.getInfo().getName());
            System.out.println("- CloudRegion:" + db.getInfo().getCloudProvider());
            System.out.println("- Default Keyspace:" + db.getInfo().getKeyspace());
        });
    }
}
```

## Integration with Spring Data

As the `CqlSession` is exposed as a bean by the starter you have nothing to do. `Spring Data` will pick it for you.

**📘 Add the starter to your Spring boot project**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-cassandra</artifactId>
  <version>${spring-data.version}</version>
</dependency>
```

**📘 Create beans as usual**

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
@Table(value = "chevrons")
public class Chevron {
    
    @PrimaryKey
    private ChevronPrimaryKey key;
    
    @Column("name")
    @CassandraType(type = Name.TEXT)
    private String name;
    
    @Column("picture")
    @CassandraType(type = Name.TEXT)
    private String picture;
}
```

```java
@Data
@PrimaryKeyClass
@AllArgsConstructor
@NoArgsConstructor
public class ChevronPrimaryKey {

    @PrimaryKeyColumn(name = "area", 
            type = PrimaryKeyType.PARTITIONED, 
            ordinal = 0)
    private String area;

    @PrimaryKeyColumn(name = "code", 
            type = PrimaryKeyType.CLUSTERED, 
            ordinal = 1, ordering = Ordering.ASCENDING)
    private int code;
}
```

**📘 Create repository**

```java
@Repository
public interface ChevronRepository extends CassandraRepository<Chevron, ChevronPrimaryKey> {

    /**
     * By Convention Spring Data Cassandra will do
     * SELECT * FROM chevrons WHERE area=''
     */
    List<Chevron> findByKeyArea(String area);
}

```



