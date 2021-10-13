This article is to design the repository directory, module name and package path for Spring Cloud Azure messaging support.

## Repository Directory
To horizontally extend the curent Spring Azure projects in azure-sdk-for-java repository, we plan to use multiple secondary directories instead of putting all modules under **sdk/spring/**. The detailed secondary directories are listed as follows:

1. spring: it's designed to contain core libraries providing common frameworks for all Azure Spring libraries and Spring Cloud starters for the supported Azure services.
2. spring-security: to provide support for Azure Active Directory on the basis of spring-security project
3. spring-messaging: to provide support for Azure Event Hubs and Azure Service Bus on the basis of spring-messaging project
4. spring-integration: to provide support for Spring Integration which also include Spring Integration support for Event Hubs and Service Bus, because the project of spring-integration-kafka is also contained in spring-integration project
5. spring-cloud-stream: to provide support for Spring Integration which also include Spring Integration support for Event Hubs and Service Bus


## Overview
The overview of the above design is shown here:


![MicrosoftTeams-image](https://user-images.githubusercontent.com/63028776/137076512-94016b94-6f50-4122-a980-1a034b0484c5.png)