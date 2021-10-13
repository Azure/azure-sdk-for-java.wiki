This article is to design the repository directory, module name and package path for Spring Cloud Azure messaging support.

## Repository Directory
To horizontally extend the curent Azure Spring projects in azure-sdk-for-java repository, we plan to use multiple secodary directories instead of putting all modules under **sdk/spring/**. For our messaging modules, we plan to support 3 main Spring frameworks: Spring Framework, Spring Integration and Spring Cloud Stream. Thus following Spring's convertion, we can have the below 5 directories:
- spring-messaging: to provide support for Azure Event Hubs and Azure Service Bus on the basis of spring-messaging project
- spring-integration: to provide support for Spring Integration which also include Spring Integration support for Event Hubs and Service Bus, because the project of spring-integration-kafka is also contained in spring-integration project
- spring-cloud: to provide support for Spring Integration which also include Spring Integration support for Event Hubs and Service Bus

## Module Name
The names of each module under the above directories are designed to follow Spring and Kakfa's convention. 

For modules to support for pure Spring abstraction, we can add the prefix of `azure-` on the basis of each spring project name, e.g. spring-messaging --> azure-spring-messaging.

For modules to support Azure services on Spring, we refer to Kafka projects: change "kafka" to the Azure service and add prefix of `azure-`, e.g. spring-kafka --> azure-spring-eventhubs.

## Package Path
The pathes of each package under the above modules are also designed to follow Spring and Kakfa's convention. 

For modules to support for pure Spring abstraction, Spring uses the unified schema as `prefix.<module-suffix>`, for spring-messaging, the package is **org.framework.messaging**. So to follow it, our package should be like `com.azure.spring.<module-suffix>` e.g. azure-spring-messaging --> com.azure.spring.messaging

For modules to support Azure services on Spring, we refer to Kafka projects: change "kafka" to the Azure service.

## Overview
The overview of the above design is shown here:

<img width="601" alt="spring-directory-4 0" src="https://user-images.githubusercontent.com/63028776/137053714-5ac00f36-1c32-4fbe-b0d7-f2a5a7b1eccc.png">
