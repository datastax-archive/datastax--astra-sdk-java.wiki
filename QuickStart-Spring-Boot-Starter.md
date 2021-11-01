This tutorial will guide through the steps to start coding with the java Astra SDK. The code is a spring boot and spring data project in order to demonstrate how the SDK can be leveraged on existing application. The code is available [here](https://github.com/datastax/astra-sdk-java/tree/main/docs/samples/sdk-quickstart-spring).

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/quickstart-spring.png?raw=true" />

## Table of content

1. [Prerequisites](#1-prerequisites)
2. [Create your project with Initializr](#2-create-an-astra-instance)
3. [Setup your project](#4-setup-your-project)
4. [Configuration](#5-configuration)
5. [Spring Data Integration](#6-test-all-apis)
6. [Spring Boot Integration](#6-test-all-apis)

## 1. Prerequisites

#### 📦 Java Development Kit (JDK) 8
- Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit**
- Validate your installation with

```bash
java --version
```

#### 📦 Apache Maven
- Use the [reference documentation](https://maven.apache.org/install.html) to install **Apache Maven**
- Validate your installation with

```bash
mvn -version
```

#### 📦 An astra Instance

- In the [Quickstart-Astra](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#2-create-an-astra-instance), the procedure to create an instance has been described. Please follow the [instructions](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#2-create-an-astra-instance)
- Note your `databaseId`, `databaseRegion` and the `keyspace` you used.

#### 📦 An Astra Token

- In the [Quickstart-Astra](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#3-create-an-astra-token), the procedure to create a token  has been described. Please follow the [instructions](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#3-create-an-astra-token)
- Note your `token` *(it should look like `AstraCS:...`)*

## 2. Create your project with Spring Initializr

To create a spring boot project, the go to is Spring Initializr available here [start.spring.io](start.spring.io). There you define the dependencies you need and configuration values. We did the work for you, simply use this [TEMPLATE LINK](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.5.6&packaging=jar&jvmVersion=1.8&groupId=com.datastax.tutorial&artifactId=sdk-quickstart-spring&name=sdk-quickstart-spring&description=Use%20Astra%20Spring%20Boot%20Starter&packageName=com.datastax.tutorial.sdk-quickstart-spring&dependencies=web,data-cassandra)

I already defined the properties for you:
* **groupId**=`com.datastax.tutorial`
* **artifactId**=s`dk-quickstart-spring`
* **dependencies**=`Spring Boot Web` and `Spring Boot Data Cassandra`

<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/spring-initializr.png?raw=true" />

## 3. Setup your project

#### ✅ Step 3a. Import the application in your favorite IDE.

Do not try to start the application immediately, you did not tell it how to connect to Cassandra.

#### ✅ Step 3b. Fix your application

With dependencies introduced by Spring Data Cassandra, Spring Boot wants to create beans to connect to Cassandra but, as of now we don't have any backend. We will fix it soon but for now let's add a couple of lines in the main class.  In order to remove  **autoconfigurations**  we use exclude clauses in the annotation `SpringBootApplication` for class `SdkQuickstartSpringApplication`.

- Edit the to match the code below

```java
package com.datastax.tutorial.sdkquickstartspring;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.cassandra.CassandraAutoConfiguration;
import org.springframework.boot.autoconfigure.data.cassandra.CassandraDataAutoConfiguration;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@SpringBootApplication(exclude = { 
  CassandraDataAutoConfiguration.class, 
  CassandraAutoConfiguration.class 
})
public class SdkQuickstartSpringApplication {

  public static void main(String[] args) {
    SpringApplication.run(SdkQuickstartSpringApplication.class, args);
  }
  
  @GetMapping("/")
  public String hello() { 
    return "OK"; 
  }
}
```

#### ✅ Step 3c. Start the application

```bash
mvn clean install spring-boot:run
```

**👁️ Expected output**
<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/spring-start-log.png?raw=true" />

- Access the default URL [http://localhost:8080/](http://localhost:8080)

You should have a sample `OK` in your webpage.

** ℹ️ Informations**

- We use `exclude` to avoid Spring-Data-Cassandra to try to connect to Cassandra for now.

- We mark the main class as a rest Controller with `@RestController`. The Spring Boot Web is the dependency need to expose rest endpoint like this

- We create some `hello()` method invoke on `GET` when you access the home page `/`. If everything is ok the application is now running, it is time to connect it to Astra...with the Starter.

## 4. Configuration


```

## 5. Spring Data Cassandra

## 6. Spring Boot

