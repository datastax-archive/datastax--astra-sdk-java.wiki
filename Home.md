<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/astra-sdk-logo.png?raw/true" />

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.datastax.astra/astra-sdk/) 

This SDK *(Software Development Kit)* makes it easy to call Stargate and/or Astra services using idiomatic Java APIs. 

- **The Stargate SDK** works with both Stargate standalone installations and Stargate deployed in Astra. With standalone Stargate deployments you will initialize the framework with the class `StargateClient` and provide the list of nodes. To test it locally please follow the [Stargate SDK quickstart](https://github.com/datastax/astra-sdk-java/wiki/Stargate-Quickstart)

- **The Astra SDK** reuses the previous library with Astra environments. You will then work with the class `AstraClient` that will configure `StargateClient` under the hood for you. As you can see on the figure below the `AstraClient` handle not only Stargate Apis but also the Astra Devops Api and Apache Pulsar deployed in Astra. To test it please follow the [Astra SDK quickstart](https://github.com/datastax/astra-sdk-java/wiki/Astra-Quickstart)

- **The Astra Spring Boot Starter** provides a straight forward way to configure both `Astra SDK` and `Spring Data Cassandra` to work with Astra. By Reading custom keys in spring boot `application.yaml` the starter will initialize for you all the beans you need. To test it please follow the [Astra Spring Boot Starter QuickStart](Astra-SpringBootStarter-Quickstart).

<center>
<img src="https://github.com/datastax/astra-sdk-java/blob/main/docs/img/sdk-overview.png?raw/true" />
</center>

## Table of Content

1. [QuickStart for local Stargate](#)
2. [QuickStart for Astra](#)
3. [QuickStart for Astra Spring Boot Starter](#)
4. [Reference Configuration for local Stargate](#)
4. [Reference Configuration for Astra](#)


