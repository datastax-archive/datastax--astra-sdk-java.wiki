
This tutorial will guide through the steps to start with the SDK using with Stargate. You can access to the full project at this [URL](#)

## Prerequisites

- **📦 Docker** : Use the [reference documentation](https://www.docker.com/products/docker-desktop) to install **Docker Desktop** in your environment and validate your installation with:

```bash
docker -v
docker run hello-world
```

- **📦 JDK 8+** : Use the [reference documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to install a **Java Development Kit** in your environment and validate your installation with:

```bash
java --version
```

- **📦 Apache Maven** : Use the [reference documentation](https://maven.apache.org/install.html) to install a **Apache Maven** in your environment and validate your installation with:

```bash
mvn -version
```

- **📦 Curl**: The tool is probably installed already, if not check [this article](https://help.ubidots.com/en/articles/2165289-learn-how-to-install-run-curl-on-windows-macosx-linux) for help, validate your installation with:

```bash
curl --help
```

## Setup your project

✅ **1a. Create the project**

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

✅ **1b. Import the project favourite IDE (IntelliJ, Eclipse, netBean, VSCode...)** and replace the `pom.xml` with the XML code below

- *Latest version* [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.stargate/stargate-sdk/)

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

✅ **1c. Delete `src/test/java`, we will experiment with main classes. 
