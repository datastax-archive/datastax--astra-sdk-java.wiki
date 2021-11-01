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

- In the Quickstart Astra, the procedure to create an instance has been described. Please follow the [instructions](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#2-create-an-astra-instance)
- Note your `databaseId`, `databaseRegion` and the `keyspace` you used.

#### 📦 An Astra Token

- In the Quickstart Astra, the procedure to create a tojen  has been described. Please follow the [instructions](https://github.com/datastax/astra-sdk-java/wiki/Quickstart-Astra#3-create-an-astra-token)
- Note your `token` *(it should look like `AstraCS:...`)*

## 2. Create your project with Initializr

start.spring.io