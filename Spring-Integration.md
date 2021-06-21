
## Integration with Spring Boot

**📘 Add the starter to your Spring boot project **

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

## Integration with Spring Data

As the `CqlSession` is exposed as a bean by the starter you have nothing to do. `Spring Data` will pick it for you.





