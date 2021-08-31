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
   it's OK to add new dependencies when develop related module.
   The new added dependency should follow the design rule.

# Project Structure analysis
The current project structure of Azure Spring Cloud Messaging is not ideal and needs reorganization. To achieve the above goals, we analyse the projects of Spring Kafka, Spring Integraion support of Apache Kafka and Spring Cloud Stream support of Apache Kafka, and thus design the structure for Azure Spring Cloud Messaging of Event Hubs, Service Bus and Storage Queue.
 
## Spring support for Apache Kafka
The following picture shows the dependency relationships between Spring projects for Apache Kafka, which includes Spring Messaging, Spirng Integration for Kafka, Spring Cloud Stream for Kafka.

As is shown in the picture, `spring-kafka` is the basic and core project as Spring support for Kafka, which is based on Spring messaging and Kafka client library. It provides core Spring messaging APIs like `KafkaTemplate` and `KafkaListener` to integrate with Kafka broker. On the basis of that, `spirng-integration-kafka` privodes implementation of Spring Integraion abstraction to serve developers familiar with Spring Integraion framework. `spring-cloud-stream-binder-kafka-core` and `spring-cloud-steam-binder-kafka` based on Spring Integraion Kafka provides the Spring Cloud Stream(SCS) implemention for SCS APIs.

![image](https://user-images.githubusercontent.com/63028776/130583843-f6ea87e7-4780-4145-979c-1544a4b6b859.png)

[Edit: Spring support Kafka]

## Spring support for Azure Event Hubs
The project of Azure Spring Cloud Messaging for Event Hubs is expected to follow the convention of Spring support for Kafka. Thus the project structure is designed as below:

![image](https://user-images.githubusercontent.com/63028776/131219636-b82d5353-763f-4866-a6e9-c4723a90224d.png)

[Edit: Spring support Event Hubs]

## Spring support for Azure Service Bus
This project covers two sub projects, one is to provide spring support for native Service Bus service, the other is to support Service Bus from JMS API.

### Spring support for native Service Bus
The project of Azure Spring Cloud Messaging for Service Bus is expected to follow the convention of Spring support for Kafka. Thus the project structure is designed as below:

![image](https://user-images.githubusercontent.com/63028776/131219618-6ac96208-f8f2-4fe4-8100-968a19c2ea54.png)

[Edit: Spring support Service Bus]

### Spring JMS support for Service Bus
This project is aimed to provide Spring JMS support to interact with Service Bus with JMS API. The project structure is designed as below:

![image](https://user-images.githubusercontent.com/63028776/131450624-d5f140bf-7ff7-4ed2-a740-3ba75ab44ee2.png)

[Edit: Spring JMS support Service Bus]

## Spring support for Azure Storage Queue
The current project of Azure Spring Cloud Messaging for Storage Queue only involves the integration of Spring Messaging and Spring Integration, we need further investigation on whether it can support Spring Cloud Stream.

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

On the basis of azure-spring-messaging components, the above modules should also contains the following components:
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
This project covers two Azure services: Azure Event Hubs and Azure Service Bus. For each service, the Azure support for Spring Cloud Stream should contain two modules: a core module containing configuration properties and a binder module for SCS abstraction, health indicator and autoconfiguration.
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

## Azure support for Spring JMS
We should have a module of
- azure-spring-servicebus-jms

This module aims to provide Spring JMS implemention integrated with Service Bus, which should provide the following components:
- All kinds of configuration provider
- Connection Factory to provide amqp connection to Service Bus

[transitive-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#transitive-dependencies
[optional-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html#optional-dependencies
[Edit: Spring support Kafka]: https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiZ3JhcGggVERcblxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EtY29yZSAtLT4gc3ByaW5nLWNsb3VkLXN0cmVhbVxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EtY29yZSAtLT4gc3ByaW5nLWludGVncmF0aW9uLWthZmthXG5cbnNwcmluZy1jbG91ZC1zdGFydGVyLXN0cmVhbS1rYWZrYSAtLT4gc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2FcbnNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLWthZmthIC0tPiBzcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1rYWZrYS1jb3JlXG5zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1rYWZrYSAtLi0-IHNwcmluZy1ib290LXN0YXJ0ZXItYWN0dWF0b3JcbnNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLWthZmthIC0uLT4gc3ByaW5nLWJvb3QtY29uZmlndXJhdGlvbi1wcm9jZXNzb3Jcblxuc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXIta2Fma2EgLS4tPiBzcHJpbmctYm9vdC1hdXRvY29uZmlndXJlXG5cblxuXG5zcHJpbmctaW50ZWdyYXRpb24ta2Fma2EgLS0-IHNwcmluZy1rYWZrYVxuc3ByaW5nLWludGVncmF0aW9uLWthZmthIC0tPiBzcHJpbmctaW50ZWdyYXRpb24tY29yZVxuc3ByaW5nLWthZmthIC0tPiBrYWZrYS1jbGllbnRcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLWNvbnRleHRcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLW1lc3NhZ2luZ1xuc3ByaW5nLWthZmthIC0tPiBzcHJpbmctdHhcbnNwcmluZy1rYWZrYSAtLT4gc3ByaW5nLXJldHJ5XG5zcHJpbmcta2Fma2EgLS4tPiBtaWNyb21ldGVyLWNvcmVcbnNwcmluZy1rYWZrYSAtLi0-IHNwcmluZy1kYXRhLWNvbW1vbnNcbnNwcmluZy1rYWZrYSAtLi0-IHJlYWN0b3ItY29yZSIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6ZmFsc2UsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit: Spring support Event Hubs]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItc3RyZWFtLWV2ZW50aHVicyAtLT4gYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItZXZlbnRodWJzXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1ldmVudGh1YnMgLS0-IGF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLWV2ZW50aHVicy1jb3JlXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1ldmVudGh1YnMgLS4tPiBzcHJpbmcxW3NwcmluZy1ib290LXN0YXJ0ZXItYWN0dWF0b3JdXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1ldmVudGh1YnMgLS4tPiBzcHJpbmcyW3NwcmluZy1ib290LWNvbmZpZ3VyYXRpb24tcHJvY2Vzc29yXVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItZXZlbnRodWJzIC0uLT4gYXp1cmUtc3ByaW5nLWNsb3VkLWF1dG9jb25maWd1cmVcbnN0eWxlIHNwcmluZzEgZmlsbDojNkRCMzNGLHN0cm9rZTojNDg3NTI5XG5zdHlsZSBzcHJpbmcyIGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOVxuXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1ldmVudGh1YnMtY29yZSAtLT4gc3ByaW5nM1tzcHJpbmctY2xvdWQtc3RyZWFtXVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItZXZlbnRodWJzLWNvcmUgLS0-IGF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1ldmVudGh1YnNcbnN0eWxlIHNwcmluZzMgZmlsbDojNkRCMzNGLHN0cm9rZTojNDg3NTI5XG5cbmF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1ldmVudGh1YnMgLS0-IGF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1jb3JlXG5henVyZS1zcHJpbmctaW50ZWdyYXRpb24tZXZlbnRodWJzIC0tPiBhenVyZS1zcHJpbmctbWVzc2FnaW5nLWV2ZW50aHVic1xuYXp1cmUtc3ByaW5nLWludGVncmF0aW9uLWNvcmUgLS0-IHNwcmluZzRbc3ByaW5nLWludGVncmF0aW9uLWNvcmVdXG5zdHlsZSBzcHJpbmc0IGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOVxuXG5henVyZS1zcHJpbmctbWVzc2FnaW5nLWV2ZW50aHVicyAtLT4gYXp1cmUtc3ByaW5nLW1lc3NhZ2luZ1xuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZy1ldmVudGh1YnMgLS0-IGF6dXJlW2F6dXJlLW1lc3NhZ2luZy1ldmVudGh1YnNdXG5henVyZS1zcHJpbmctbWVzc2FnaW5nIC0tPiBzcHJpbmc1W3NwcmluZy1tZXNzYWdpbmddXG5zdHlsZSBhenVyZSBmaWxsOiMyRkE2RkYsc3Ryb2tlOiMwMDVEQTJcbnN0eWxlIHNwcmluZzUgZmlsbDojNkRCMzNGLHN0cm9rZTojNDg3NTI5IiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjpmYWxzZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9
[Edit: Spring support Service Bus]: https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItc3RyZWFtLXNlcnZpY2VidXMgLS0-IGF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXNlcnZpY2VidXNcbmF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXNlcnZpY2VidXMgLS0-IGF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXNlcnZpY2VidXMtY29yZVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItc2VydmljZWJ1cyAtLi0-IHNwcmluZzFbc3ByaW5nLWJvb3Qtc3RhcnRlci1hY3R1YXRvcl1cbmF6dXJlLXNwcmluZy1jbG91ZC1zdHJlYW0tYmluZGVyLXNlcnZpY2VidXMgLS4tPiBzcHJpbmcyW3NwcmluZy1ib290LWNvbmZpZ3VyYXRpb24tcHJvY2Vzc29yXVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItc2VydmljZWJ1cyAtLi0-IGF6dXJlLXNwcmluZy1jbG91ZC1hdXRvY29uZmlndXJlXG5zdHlsZSBzcHJpbmcxIGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOVxuc3R5bGUgc3ByaW5nMiBmaWxsOiM2REIzM0Ysc3Ryb2tlOiM0ODc1MjlcblxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0cmVhbS1iaW5kZXItc2VydmljZWJ1cy1jb3JlIC0tPiBzcHJpbmczW3NwcmluZy1jbG91ZC1zdHJlYW1dXG5henVyZS1zcHJpbmctY2xvdWQtc3RyZWFtLWJpbmRlci1zZXJ2aWNlYnVzLWNvcmUgLS0-IGF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1zZXJ2aWNlYnVzXG5zdHlsZSBzcHJpbmczIGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOVxuXG5henVyZS1zcHJpbmctaW50ZWdyYXRpb24tc2VydmljZWJ1cyAtLT4gYXp1cmUtc3ByaW5nLWludGVncmF0aW9uLWNvcmVcbmF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1zZXJ2aWNlYnVzIC0tPiBhenVyZS1zcHJpbmctbWVzc2FnaW5nLXNlcnZpY2VidXNcbmF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1jb3JlIC0tPiBzcHJpbmc0W3NwcmluZy1pbnRlZ3JhdGlvbi1jb3JlXVxuc3R5bGUgc3ByaW5nNCBmaWxsOiM2REIzM0Ysc3Ryb2tlOiM0ODc1MjlcblxuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZy1zZXJ2aWNlYnVzIC0tPiBhenVyZS1zcHJpbmctbWVzc2FnaW5nXG5henVyZS1zcHJpbmctbWVzc2FnaW5nLXNlcnZpY2VidXMgLS0-IGF6dXJlW2F6dXJlLW1lc3NhZ2luZy1zZXJ2aWNlYnVzXVxuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZyAtLT4gc3ByaW5nNVtzcHJpbmctbWVzc2FnaW5nXVxuc3R5bGUgYXp1cmUgZmlsbDojMkZBNkZGLHN0cm9rZTojMDA1REEyXG5zdHlsZSBzcHJpbmc1IGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOSIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6ZmFsc2UsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit: Spring JMS support Service Bus]: https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItc2VydmljZWJ1cy1qbXMgLS0-IGF6dXJlLXNwcmluZy1zZXJ2aWNlYnVzLWptc1xuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItc2VydmljZWJ1cy1qbXMgLS0-IGF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyXG5henVyZS1zcHJpbmctc2VydmljZWJ1cy1qbXMgLS0-IGF6dXJlLXNwcmluZy1tZXNzYWdpbmctc2VydmljZWJ1c1xuYXp1cmUtc3ByaW5nLXNlcnZpY2VidXMtam1zIC0tPiBhenVyZTFbYXp1cmUtc2VydmljZWJ1cy1qbXNdXG5henVyZS1zcHJpbmctc2VydmljZWJ1cy1qbXMgLS0-IHNwcmluZzFbc3ByaW5nLWptc11cbmF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyIC0tPiBhenVyZTJbYXp1cmUtc3ByaW5nLWNsb3VkLWF1dG9jb25maWd1cmVdXG5henVyZTJbYXp1cmUtc3ByaW5nLWNsb3VkLWF1dG9jb25maWd1cmVdIC0uLT4gYXp1cmUxW2F6dXJlLXNlcnZpY2VidXMtam1zXVxuYXp1cmUyW2F6dXJlLXNwcmluZy1jbG91ZC1hdXRvY29uZmlndXJlXSAtLi0-IHNwcmluZzFbc3ByaW5nLWptc11cbnN0eWxlIHNwcmluZzEgZmlsbDojNkRCMzNGLHN0cm9rZTojNDg3NTI5XG5zdHlsZSBhenVyZTEgZmlsbDojMkZBNkZGLHN0cm9rZTojMDA1REEyXG5zdHlsZSBhenVyZTIgZmlsbDojMkZBNkZGLHN0cm9rZTojMDA1REEyIiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRlZmF1bHRcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjpmYWxzZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9
[Edit: Spring support Storage Queue]: https://mermaid-js.github.io/mermaid-live-editor/edit#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWludGVncmF0aW9uLXN0b3JhZ2UtcXVldWUgLS0-IGF6dXJlLXNwcmluZy1pbnRlZ3JhdGlvbi1jb3JlXG5henVyZS1zcHJpbmctaW50ZWdyYXRpb24tc3RvcmFnZS1xdWV1ZSAtLT4gYXp1cmUtc3ByaW5nLW1lc3NhZ2luZy1zdG9yYWdlLXF1ZXVlXG5henVyZS1zcHJpbmctaW50ZWdyYXRpb24tY29yZSAtLT4gc3ByaW5nNFtzcHJpbmctaW50ZWdyYXRpb24tY29yZV1cbnN0eWxlIHNwcmluZzQgZmlsbDojNkRCMzNGLHN0cm9rZTojNDg3NTI5XG5cbmF6dXJlLXNwcmluZy1tZXNzYWdpbmctc3RvcmFnZS1xdWV1ZSAtLT4gYXp1cmUtc3ByaW5nLW1lc3NhZ2luZ1xuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZy1zdG9yYWdlLXF1ZXVlIC0tPiBhenVyZVthenVyZS1zdG9yYWdlLXF1ZXVlXVxuYXp1cmUtc3ByaW5nLW1lc3NhZ2luZyAtLT4gc3ByaW5nNVtzcHJpbmctbWVzc2FnaW5nXVxuc3R5bGUgYXp1cmUgZmlsbDojMkZBNkZGLHN0cm9rZTojMDA1REEyXG5zdHlsZSBzcHJpbmc1IGZpbGw6IzZEQjMzRixzdHJva2U6IzQ4NzUyOSIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6ZmFsc2UsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ