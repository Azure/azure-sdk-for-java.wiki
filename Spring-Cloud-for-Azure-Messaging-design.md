# Overview
In Spring Cloud for Azure 4.0 we are going to reorganize Azure Spring Cloud Messaging projects to follow Spring abstraction of messaging projects, in order to make our projects easy to be integrated with more features of Spring abstraction.

# Problems
1. Flat and over-aggregated project structure.
   - All fundamental classes are placed in azure-spring-ingetraion-core neglating their internal hierarchical relationships.
   - Customers cannot follow Spring abstraction to use associated APIs from current Azure Spring Cloud Messaging modules.
2. Unreasonable dependency relationships violating Spring conventions.
   - azure-spring-cloud-messaging depends on azure-spring-integration-core, which is incorrect and is confusing to users.

# Goals
Make the structure of Azure Spring Cloud Messaging projects follow Spring conventions, to be specific:
1. Azure Spring Cloud Messaging projects should have similar sub-modules aligned Spring, including Spring Messaging, Spring Integraion and Spring Cloud Stream.
2. The dependency relationships of Azure Spring Cloud Messaging projects shoule be aligned with Spring convention.
3. The way curent Java classes being organized should follow associated Spring projects.

# Dependency relationship maps in this doc.
1. Explanation of line type.
   - **Solid lines**: [transitive-dependencies].
   - **Dashed lines**: [optional-dependencies].
2. The dependency is not fixed all the time, 
   it‘s OK to add new dependencies when develop related module.
   The new added dependency should follow the design rule.

# Structure of dependency relationships

## Spring Cloud Stream Kafka dependencies
![image](https://user-images.githubusercontent.com/63028776/130583843-f6ea87e7-4780-4145-979c-1544a4b6b859.png)

[Edit: Spring Cloud Stream Kafka dependencies]

## Azure Spring Cloud Stream dependencies
![image](https://user-images.githubusercontent.com/63028776/130633443-bd044b98-de43-4ed1-aa74-498d982a971f.png)

[Edit: Azure Spring Cloud Stream dependencies]

# Module introduction
With reference of Spring support for Apache Kafka, we reorganize the structure of Azure Spring Cloud Messaging modules to meet the goal of 4.0. Modules include azure spring messaging, azure spirng integration and azure spring cloud stream binder.
## Azure support for Spring Messaging
This project covers three Azure services: Azure Event Hubs, Azure Service Bus and Azure Storage Queue. For each service, the Azure support for Spring Messaging should contain two modules: a core module implements Spring Messaging abstraction and common utils applied with all Azure Messaging services, the other module implements customization with each service and client factories.
### Azure Spring Messaging
The module is based on spring-messaging and should provide the following components:
- Message Converter to transfer between Spring message and service message
- Message header
- Exception of message handling
- Checkpointer to abstract the check point behavior of different Azure services

### Azure Spring Messaging for services
We should have three sub modules as 
- azure-spring-messaging-eventhubs
- azure-spring-messaging-servicebus
- azure-spring-messaging-storage-queue

On the top of components of azure-spring-messaging, the above modules should also contains the following components:
- Client Factory to build clients
- Operation to perform different message publishing and receiving operation

## Azure support for Spring Integration
This project covers three Azure services: Azure Event Hubs, Azure Service Bus and Azure Storage Queue. For each service, the Azure support for Spring Integration should contain two modules: a core module implements basic Spring Integration abstraction and the other module implements customization with each service.
### Azure Spring Integration Core
The module is based on spring-integration-core and should provide the following components:
- Inbound Channel Adapter to receive messages from the broker
- Message Handler to publish messages from the broker

### Azure Spring Integration for services
We should have three sub modules as 
- azure-spring-integration-eventhubs
- azure-spring-integration-servicebus
- azure-spring-integration-storage-queue

## Azure support for Spring Cloud Stream Binder 
This project covers two Azure services: Azure Event Hubs and Azure Service Bus. For each service, the Azure support for Spring Cloud Stream(SCS) should contain two modules: a core module containing configuration properties and a binder module for SCS abstraction, health indicator and autoconfiguration.
### Azure Spring Cloud Stream Binder Core
We should have two modules as 
- azure-spring-cloud-stream-binder-eventhubs-core
- azure-spring-cloud-stream-binder-servicebus-core

The core module should provide the following components:
- Binding properties, which is to describe extended consumer/producer properties for Azure services
- Provisioner that allow users to provision destinations
- Destination that describe the broker destination

### Azure Spring Cloud Stream Binder
We should have two modules as 
- azure-spring-cloud-stream-binder-eventhub
- azure-spring-cloud-stream-binder-servicebus

The binder module should provide the following components:
- Message Channel Binder that integrate with SCS binder abstraction
- Autoconfiguration and customizer to provide binder configuration and enable to customize each clients
- Health Indicator


[transitive-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#transitive-dependencies
[optional-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html#optional-dependencies
[Edit: Spring Cloud Stream Kafka dependencies]: https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiZ3JhcGggVERcblxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EtY29yZSAtLT4gc3ByaW5nLWNsb3VkLXN0cmVhbVxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EtY29yZSAtLT4gc3ByaW5nLWludGVncmF0aW9uLWthZmthXG5cbnNwcmluZy1jbG91ZC1zdGFydGVyLXN0cmVhbS1rYWZrYSAtLT4gc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2FcbnNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLWthZmthIC0tPiBzcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1rYWZrYS1jb3JlXG5zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1rYWZrYSAtLi0-IHNwcmluZy1ib290LXN0YXJ0ZXItYWN0dWF0b3JcbnNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLWthZmthIC0uLT4gc3ByaW5nLWJvb3QtY29uZmlndXJhdGlvbi1wcm9jZXNzb3Jcblxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EgLS4tPiBzcHJpbmctYm9vdC1hdXRvY29uZmlndXJlXG5cblxuXG5zcHJpbmctaW50ZWdyYXRpb24ta2Fma2EgLS0-IHNwcmluZy1rYWZrYVxuc3ByaW5nLWludGVncmF0aW9uLWthZmthIC0tPiBzcHJpbmctaW50ZWdyYXRpb24tY29yZVxuc3ByaW5nLWthZmthIC0tPiBrYWZrYS1jbGllbnRcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLWNvbnRleHRcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLW1lc3NhZ2luZ1xuc3ByaW5nLWthZmthIC0tPiBzcHJpbmctdHhcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLXJldHJ5XG5zcHJpbmcta2Fma2EgLS4tPiBtaWNyb21ldGVyLWNvcmVcbnNwcmluZy1rYWZrYSAtLi0-IHNwcmluZy1kYXRhLWNvbW1vbnNcbnNwcmluZy1rYWZrYSAtLi0-IHJlYWN0b3ItY29yZSIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6ZmFsc2UsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit: Azure Spring Cloud Stream dependencies]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItc3RyZWFtLXh4eCAtLT4gYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIteHh4XG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci14eHggLS0-IGF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXh4eC1jb3JlXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci14eHggLS4tPiBwZW5kaW5nMShzcHJpbmctYm9vdC1zdGFydGVyLWFjdHVhdG9yKVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIteHh4IC0uLT4gcGVuZGluZzIoc3ByaW5nLWJvb3QtY29uZmlndXJhdGlvbi1wcm9jZXNzb3IpXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci14eHggLS4tPiBhenVyZS1zcHJpbmctY2xvdWQtYXV0b2NvbmZpZ3VyZVxuc3R5bGUgcGVuZGluZzEgZmlsbDojY2NmLHN0cm9rZTojZjY2LHN0cm9rZS13aWR0aDoycHgsc3Ryb2tlLWRhc2hhcnJheTogNSwgNVxuc3R5bGUgcGVuZGluZzIgZmlsbDojY2NmLHN0cm9rZTojZjY2LHN0cm9rZS13aWR0aDoycHgsc3Ryb2tlLWRhc2hhcnJheTogNSwgNVxuXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci14eHgtY29yZSAtLT4gcGVuZGluZzMoc3ByaW5nLWNsb3VkLXN0cmVhbSlcbmF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXh4eC1jb3JlIC0tPiBhenVyZS1zcHJpbmctaW50ZWdyYXRpb24teHh4XG5zdHlsZSBwZW5kaW5nMyBmaWxsOiNjY2Ysc3Ryb2tlOiNmNjYsc3Ryb2tlLXdpZHRoOjJweCxzdHJva2UtZGFzaGFycmF5OiA1LCA1XG5cbmF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi14eHggLS0-IGF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1jb3JlXG5henVyZS1zcHJpbmctaW50ZWdyYXRpb24teHh4IC0tPiBhenVyZS1zcHJpbmctbWVzc2FnaW5nLXh4eFxuYXp1cmUtc3ByaW5nLWludGVncmF0aW9uLWNvcmUgLS0-IHBlbmRpbmc0KHNwcmluZy1pbnRlZ3JhdGlvbi1jb3JlKVxuc3R5bGUgcGVuZGluZzQgZmlsbDojY2NmLHN0cm9rZTojZjY2LHN0cm9rZS13aWR0aDoycHgsc3Ryb2tlLWRhc2hhcnJheTogNSwgNVxuXG5henVyZS1zcHJpbmctbWVzc2FnaW5nLXh4eCAtLT4gYXp1cmUtc3ByaW5nLW1lc3NhZ2luZ1xuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZy14eHggLS0-IGF6dXJlLW1lc3NhZ2luZy14eHhcbmF6dXJlLXNwcmluZy1tZXNzYWdpbmcgLS0-IHBlbmRpbmc1KHNwcmluZy1tZXNzYWdpbmcpXG5zdHlsZSBwZW5kaW5nNSBmaWxsOiNjY2Ysc3Ryb2tlOiNmNjYsc3Ryb2tlLXdpZHRoOjJweCxzdHJva2UtZGFzaGFycmF5OiA1LCA1IiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjpmYWxzZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9