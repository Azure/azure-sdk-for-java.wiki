# Spring Cloud Azure 4.0 Reference



[TOC]

## Preface

Spring Cloud Azure offers a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

## What's New in 4.0 since 3.10.x

This section covers the changes made from version 3.10 to version 4.0.0-beta.1. 

### Unified Branding and Development Experience

1. Unified project name will make it easier for developers or users to get started with the libaries.
2. Artifact ids are unified and renamed according to related Spring projects, make it easier to locate the libraries you need.
3. Properties are unified to provide a consistent development experience.

### Single BOM Makes Dependency Management Easier

Merged two dependency BOMs into one made dependency management much easier.

### More Flexible and Secure Authentication

1. Managed Identity supported for first party Azure SDKs, which enables building credential-free applications.
2. Credential chain enabled by default, will find credentials from running environment, in the order of application properties, environment variables, managed identity, Intellij IDEA, Visual Studio Code, Azure CLI, and Azure PowerShell. It will provide better develpment experience. 
3. All authentication methods supported for each SDK client, could configure different authentication methods for each sdk client in a flexible way.
4. Providing authentication not only in Azure service level, but also supports configuring at finer resource leve, such as configuring authentication for a Service Bus queue or Event Hubs event hub.

### All Azure SDK clients Can Be Auto-Configured in a Spring Boot Fashion

1. Synchronous and asynchronous clients are both auto-configured.
2. Users are not blocked to use Azure SDK features with raw clients.

### More Production Ready Features Added

1. Health indicator support will be automatically enabled for all Azure SDKs. 
2. Spring Cloud Sleuth support is ready for all the HTTP-based Azure SDKs, all Azure SDKs' activities can be traced.

### Project Structure Refactored

1. Make the dependency structure between azure Spring modules clearer, each project has clear responsibility.
2. Enable users with different Spring abstractions such as Spring Data, Spring Integration to integrate Azure services easily.
3. Support all programming models supported by Spring which can be integrated with our Azure services.

## Introduction

This first part of the reference documentation is a high-level overview of Spring Cloud Azure and the underlying concepts and some code snippets that can help you get up and running as quickly as possible.



This project consists of ...

### Spring Boot Support

Provides support for authentication and auto-configuration, provides starters for all Azure SDK, contains components:

Spring Cloud Azure Starters are a set of convenient dependency descriptors to include in your application. It boosts your Spring Boot application developement with Azure services. For example, if you want to get started using Spring and Azure Cosmos DB for data persistence, include the `spring-cloud-azure-starter-cosmos` dependency in your project.

#### Production Ready Support

Starter for using Spring Boot’s Actuator which provides production ready features to help you monitor and manage your application

Actuator endpoints let you monitor and interact with your application. `Spring Boot Actuator` provides the infrastructure required for actuator endpoints.

This module extends the `Spring Boot Actuator` module and provides the actuating support for Azure servcies.

// add actuator starter

spring-cloud-azure-starter-actuator

### Spring Data Support

### Spring Security Support

### Spring Integration Support

Spring Integration Extension for Azure provides Spring Integration adapters for the various services provided by the [Azure SDK for Java](https://github.com/Azure/azure-sdk-for-java/). Below is a list of supported adapters:

- spring-integration-azure-eventhbus
- spring-integration-azure-servicebus
- spring-integration-azure-storage-queue

### Spring Cloud Stream Support

Spring Cloud Stream is a framework for building highly scalable event-driven microservices connected with shared messaging systems.

The framework provides a flexible programming model built on already established and familiar Spring idioms and best practices, including support for persistent pub/sub semantics, consumer groups, and stateful partitions.

Current binder implementations include:

- spring-cloud-azure-stream-binder-eventhubs
- spring-cloud-azure-stream-binder-servicebus

## Getting Started

### Setting up Dependencies

#### Bill of Material (BOM)

#### Starter Dependencies

Spring Cloud Azure Starters are a set of convenient dependency descriptors to include in your application. Each starter contains all the dependencies and transitive dependencies needed to begin using their corresponding Spring Cloud Azure module. It boosts your Spring Boot application developement with Azure services.

 For example, if you want to get started using Spring and Azure Cosmos DB for data persistence, include the `spring-cloud-azure-starter-cosmos` dependency in your project.

The following application starters are provided by Spring Cloud Azure under the `com.azure.spring` group:

| Name                                            | Description                                                  |
| ----------------------------------------------- | ------------------------------------------------------------ |
| spring-cloud-azure-starter                      | Core starter, including auto-configuration support           |
| spring-cloud-azure-starter-active-directory     | Starter for using Azure Active Directory with Spring Security |
| spring-cloud-azure-starter-active-directory-b2c | Starter for using Azure Active Directory B2C with Spring Security |
| spring-cloud-azure-starter-appconfiguration     | Starter for using Azure App Configuration                    |
| spring-cloud-azure-starter-cosmos               | Starter for using Azure Cosmos DB                            |
| spring-cloud-azure-starter-eventhubs            | Starter for using Azure Event Hubs                           |
| spring-cloud-azure-starter-keyvault-secrets     | Starter for using Azure Key Vault Secrets                    |
| spring-cloud-azure-starter-servicebus           | Starter for using Azure Service Bus                          |
| spring-cloud-azure-starter-servicebus-jms       | Starter for using Azure Service Bus and JMS                  |
| spring-cloud-azure-starter-storage-blob         | Starter for using Azure Storage Blob                         |
| spring-cloud-azure-starter-storage-file-share   | Starter for using Azure Storage File Share                   |
| spring-cloud-azure-starter-storage-queue        | Starter for using Azure Storage Queue                        |
| spring-cloud-azure-starter-actuator             | Starter for using Spring Boot’s Actuator which provides production ready features |

Below are starters for **Spring Data** support:

| Name                                   | Description                                                 |
| -------------------------------------- | ----------------------------------------------------------- |
| spring-cloud-azure-starter-data-cosmos | Starter for using Azure Cosmos DB and Spring Data Cosmos DB |

Below are starters for **Spring Integration** support:

| Name                                                 | Description                                                  |      |
| ---------------------------------------------------- | ------------------------------------------------------------ | ---- |
| spring-cloud-azure-starter-integration-eventhubs     | Starter for using Azure Event Hubs and Spring Integration    |      |
| spring-cloud-azure-starter-integration-servicebus    | Starter for using Azure Service Bus and Spring Integration   |      |
| spring-cloud-azure-starter-integration-storage-queue | Starter for using Azure Storage Queue and Spring Integration |      |

Below are starters for **Spring Cloud Stream** support:

| Name                                         | Description                                                  |
| -------------------------------------------- | ------------------------------------------------------------ |
| spring-cloud-azure-starter-stream-eventhubs  | Starter for using Azure Event Hubs and Spring Cloud Stream Binder |
| spring-cloud-azure-starter-stream-servicebus | Starter for using Azure Service Bus and Spring Cloud Stream Binde |

### Learning Spring Cloud Azure

#### Sample Applications

https://github.com/Azure-Samples/azure-spring-boot-samples

## Reference

### Configuration

Most of Azure Service SDKs could divided into two categories by transport type, HTTP-based and AMQP-based. There're properties that are common to all SDKs such as authentication principals and Azure environment settings. Or common to all HTTP-based clients, such as setting logging level to log http requests and responses. In Spring Cloud Azure 4.0 we added five common categories of configuration properties, which could be specified to each Azure service.

| Prefix                                           | Description                                                  |
| ------------------------------------------------ | ------------------------------------------------------------ |
| spring.cloud.azure.*\<azure-service>*.client     | To configure the transport clients underneath one Azure service SDK. |
| spring.cloud.azure.*\<azure-service>*.credential | To configure how to authenticate with Azure Active Directory for one Azure service SDK.. |
| spring.cloud.azure.*\<azure-service>*.profile    | To configure the Azure cloud environment one Azure service SDK. |
| spring.cloud.azure.*\<azure-service>*.proxy      | To configure the proxy options for one Azure service SDK.    |
| spring.cloud.azure.*\<azure-service>*.retry      | To configure the retry options apply to one Azure service SDK. |

There're some properties that could be shared among different Azure services, for example using the same service principal to access Azure Cosmos DB and Azure Event Hubs. Spring Cloud Azure 4.0 allows developers to define properties that apply to all Azure SDKs in the namespace `spring.cloud.azure`. 

| Prefix                        | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| spring.cloud.azure.client     | To configure the transport clients apply to all Azure SDKs by default. |
| spring.cloud.azure.credential | To configure how to authenticate with Azure Active Directory for all Azure SDKs by default. |
| spring.cloud.azure.profile    | To configure the Azure cloud environment for all Azure SDKs by default. |
| spring.cloud.azure.proxy      | To configure the proxy options apply to all Azure SDK clients by default. |
| spring.cloud.azure.retry      | To configure the retry options apply to all Azure SDK clients by default. |

Please note that propeties configured under each Azure service will override the global configurations.

The configuration properties' prefixes have been unified to `spring.cloud.azure` namespace since Spring Cloud Azure 4.0, it will make configuration proeprties more consistent and configuring it in a more intuitive way. Here's a quick review of the prefixes of supported Azure services.

| Azure Service               | Configuration Property Prefix           |
| --------------------------- | --------------------------------------- |
| Azure App Configuration     | spring.cloud.azure.appconfiguration     |
| Azure Cosmos DB             | spring.cloud.azure.cosmos               |
| Azure Event Hubs            | spring.cloud.azure.eventhubs            |
| Azure Key Vault Certificate | spring.cloud.azure.keyvault.certificate |
| Azure Key Vault Secret      | spring.cloud.azure.keyvault.secret      |
| Azure Service Bus           | spring.cloud.azure.servicebus           |
| Azure Storage Blob          | spring.cloud.azure.storage.blob         |
| Azure Storage File Share    | spring.cloud.azure.storage.fileshare    |
| Azure Storage Queue         | spring.cloud.azure.storage.queue        |

### Authentication (xiaolu)

#### Authenticate with Azure Active Directory

#### Managed Identity

We encourage using manged identity ...

pattern

#### default token credential chain

> scary error logs

### Production Ready

If you choose to add Spring Cloud Azure Actuator, include actuator dependencies.

```xml
<dependency>
    <groupId>com.azure.spring</groupId>
    <artifactId>spring-cloud-azure-starter-actuator</artifactId>
</dependency>
```

#### Enable Health Indicator

 for Cosmos DB, add `management.health.azure-cosmos.enabled=true` to application.yaml.

```yml
management.health.azure-cosmos.enabled: true
```

// TODO add table for all servcies

> Warnign: Call `http://{hostname}:{port}/actuator/health/cosmos` to get the Cosmos DB health info. **Please note**: it will calculate [RUs](https://docs.microsoft.com/azure/cosmos-db/request-units).

#### Enable Sleuth

#### Integrate with Azure Monitor

### Auto-Configure Azure SDK Clients (@xiaolu)



### Resource Handling （@zhihao)

#### Dependency Setup

#### Configuration

for full configurations, check appendix

#### Basic Usage

#### Samples



### Secret Management (kv secrets @rujun)

brief introduction of the project

Spring Cloud Azure provides:



#### Dependency Setup

#### Configuration

for full configurations, check appendix

#### Basic Usage

#### Samples

### Spring Data Support (@zhihao)

#### Cosmos DB

brief introduction of the project

#### Dependency Setup

#### Configuration

for full configurations, check appendix

#### Basic Usage

#### Samples



### Spring Security with Azure AD (@rujun)

#### Dependency Setup

#### Configuration

for full configurations, check appendix

#### Basic Usage

#### Samples

### Spring Integration Support (@yiliu)

Provide Spring Integration support for these Azure serices: eh, sb, storage q

#### Spring Integration with Azure Event Hubs

##### Dependency Setup

##### Configuration

for full configurations, check appendix

##### Basic Usage

##### Samples

#### Spring Integration with Azure Service Bus

##### Dependency Setup

##### Configuration

for full configurations, check appendix

##### Basic Usage

##### Samples

### Spring Cloud Stream Support (@gary)

#### spring-cloud-azure-stream-binder-eventhubs

The project provides **Spring Cloud Stream Binder for Azure Event Hubs** which allows you to build message-driven
microservice using **Spring Cloud Stream** based on [Azure Event Hubs][azure_event_hub] service.

[Source code][src] | [Package (Maven)][package] | [API reference documentation][refdocs] | [Product documentation][docs] | [Samples][sample]

## Getting started

### Prerequisites
- [Environment checklist][environment_checklist]

### Include the package
1. [Add azure-spring-cloud-dependencies].
1. Add dependency. `<version>` can be skipped because we already add `azure-spring-cloud-dependencies`.
```xml
<dependency>
  <groupId>com.azure.spring</groupId>
  <artifactId>spring-cloud-azure-stream-binder-eventhubs</artifactId>
</dependency>
```

## Key concepts

### EventHub Binder Overview

The Spring Cloud Stream Binder for Azure Event Hubs provides the binding implementation for the Spring Cloud Stream.
This implementation uses Spring Integration Event Hub Channel Adapters at its foundation. From design's perspective,
Event Hub is similar as Kafka. Also, Event Hub could be accessed via Kafka API. If your project has tight dependency
on Kafka API, you can try [Event Hub with Kafka API Sample][kafka_sample]
#### Consumer Group

Event Hub provides similar support of consumer group as Apache Kafka, but with slight different logic. While Kafka
stores all committed offsets in the broker, you have to store offsets of event hub messages
being processed manually. Event Hub SDK provide the function to store such offsets inside Azure Storage Account. So
that's why you have to fill `spring.cloud.stream.eventhubs.checkpoint-storage-account`.

#### Partitioning Support

Event Hub provides a similar concept of physical partition as Kafka. But unlike Kafka's auto rebalancing between consumers and partitions, Event Hub provides a kind of preemptive mode. The storage account acts as a lease to determine which partition is owned by which consumer. When a new consumer starts, it will try to steal some partitions
from most heavy-loaded consumers to achieve the workload balancing.

#### Batch Consumer Support
Azure Event Hubs Spring Cloud Stream Binder supports
[Spring Cloud Stream Batch Consumer feature](https://docs.spring.io/spring-cloud-stream/docs/3.1.2/reference/html/spring-cloud-stream.html#_batch_consumers).

When enabled, an **org.springframework.messaging.Message** of which the payload is a list of batched events will be received and passed to the consumer function. Each message header is also converted as a list, of which the content is the associated header value parsed from each event. For the communal headers of **com.azure.spring.integration.core.AzureHeaders#RAW_PARTITION_ID** and **com.azure.spring.integration.core.AzureHeaders.CHECKPOINTER**, they are presented as a single value for the entire batch of events share the same one. Note, the checkpoint header only exists when **MANUAL** checkpoint mode is used.

Checkpointing of batch consumer supports two modes: BATCH and MANUAL. BATCH mode is an auto checkpointing mode to checkpoint the entire batch of events together once they are received by the binder. MANUAL mode is to checkpoint the events by users. When used, the
**com.azure.spring.integration.core.api.reactor.Checkpointer** will be passes into the message header, and users could use it to do checkpointing.

The batch size can be specified by properties of `max-size` and `max-wait-time` with prefix as `spring.cloud.stream.
eventhubs.bindings.<binding-name>.consumer.batch.`. See the below section for more information about the
[configuration](#batch-consumer) and [examples](#batch-consumer-sample).
## Examples

Please use this [sample][sample] as a reference for how to use this binder.

### Configuration Options

The binder provides the following configuration options in `application.properties`.

#### Spring Cloud Azure Properties ####

|Name | Description | Required | Default
|:---|:---|:---|:---
spring.cloud.azure.auto-create-resources | If enable auto-creation for Azure resources |  | false
spring.cloud.azure.region | Region name of the Azure resource group, e.g. westus | Yes if spring.cloud.azure.auto-create-resources is enabled. |
spring.cloud.azure.environment | Azure Cloud name for Azure resources, supported values are  `azure`, `azurechina`, `azure_germany` and `azureusgovernment` which are case insensitive | |azure | 
spring.cloud.azure.client-id | Client (application) id of a service principal or Managed Service Identity (MSI) | Yes if service principal or MSI is used as credential configuration. |
spring.cloud.azure.client-secret | Client secret of a service principal | Yes if service principal is used as credential configuration. |
spring.cloud.azure.msi-enabled | If enable MSI as credential configuration | Yes if MSI is used as credential configuration. | false
spring.cloud.azure.resource-group | Name of Azure resource group | Yes if service principal or MSI is used as credential configuration. |
spring.cloud.azure.subscription-id | Subscription id of an MSI | Yes if MSI is used as credential configuration. |
spring.cloud.azure.tenant-id | Tenant id of a service principal | Yes if service principal is used as credential configuration. |
spring.cloud.azure.eventhub.connection-string | Event Hubs Namespace connection string | Yes if connection string is used as Event Hubs credential configuration |
spring.cloud.azure.eventhub.checkpoint-storage-account | StorageAccount name for message checkpoint | Yes
spring.cloud.azure.eventhub.checkpoint-access-key | StorageAccount access key for message checkpoint | Yes if StorageAccount access key is used as StorageAccount credential configuration
spring.cloud.azure.eventhub.checkpoint-container | StorageAccount container name for message checkpoint | Yes
spring.cloud.azure.eventhub.namespace | Event Hub Namespace. Auto creating if missing | Yes if service principal or MSI is used as credential configuration. |

#### Common Producer Properties ####

You can use the producer configurations of **Spring Cloud Stream**,
it uses the configuration with the format of `spring.cloud.stream.bindings.<channelName>.producer`.

##### Partition configuration

The system will obtain the parameter `PartitionSupply` to send the message,
the following is the process of obtaining the priority of the partition ID and key:

![Create PartitionSupply parameter process](resource/create-partition-supply-process.png)

The following are configuration items related to the producer:

**_partition-count_**

The number of target partitions for the data, if partitioning is enabled.

Default: 1

**_partition-key-extractor-name_**

The name of the bean that implements `PartitionKeyExtractorStrategy`.
The partition handler will first use the `PartitionKeyExtractorStrategy#extractKey` method to obtain the partition key value.

Default: null

**_partition-key-expression_**

A SpEL expression that determines how to partition outbound data.
When interface `PartitionKeyExtractorStrategy` is not implemented, it will be called in the method `PartitionHandler#extractKey`.

Default: null

For more information about setting partition for the producer properties, please refer to the [Producer Properties of Spring Cloud Stream][spring_cloud_stream_current_producer_properties].

#### Event Hub Producer Properties ####

It supports the following configurations with the format of `spring.cloud.stream.eventhubs.bindings.<channelName>.producer`.

**_sync_**

Whether the producer should act in a synchronous manner with respect to writing messages into a stream. If true, the
producer will wait for a response from Event Hub after a send operation.

Default: `false`

**_send-timeout_**

Effective only if `sync` is set to true. The amount of time to wait for a response from Event Hub after a send operation, in milliseconds.

Default: `10000`

#### Common Consumer Properties ####

You can use the below consumer configurations of **Spring Cloud Stream**,
it uses the configuration with the format of `spring.cloud.stream.bindings.<channelName>.consumer`.

##### Batch Consumer

When `spring.cloud.stream.bindings.<binding-name>.consumer.batch-mode` is set to `true`, all of the received events
will be presented as a `List<?>` to the consumer function. Otherwise, the function will be called with one event at a time.
The size of the batch is controlled by Event Hubs consumer properties `max-size`(required) and `max-wait-time`
(optional); refer to the [below section](#event-hub-consumer-properties) for more information.

**_batch-mode_**

Whether to enable the entire batch of messages to be passed to the consumer function in a `List`.

Default: `False`

#### Event Hub Consumer Properties ####

It supports the following configurations with the format of `spring.cloud.stream.eventhubs.bindings.<channelName>.consumer`.

**_start-position_**

Whether the consumer receives messages from the beginning or end of event hub. if `EARLIEST`, from beginning. If
`LATEST`, from end.

Default: `LATEST`

**_checkpoint-mode_**

The mode in which checkpoints are updated.

`RECORD`, `default` mode. Checkpoints occur after each record is successfully processed by user-defined message
handler without any exception. If you use `StorageAccount` as checkpoint store, this might become botterneck.

`BATCH`, checkpoints occur after each batch of messages successfully processed by user-defined message handler
without any exception. Be aware that batch size could be any value and `BATCH` mode is only supported when consume
batch
mode is set true.

`MANUAL`, checkpoints occur on demand by the user via the `Checkpointer`. You can do checkpoints after the message has been successfully processed. `Message.getHeaders.get(AzureHeaders.CHECKPOINTER)`callback can get you the `Checkpointer` you need. Please be aware all messages in the corresponding Event Hub partition before this message will be considered as successfully processed.

`PARTITION_COUNT`, checkpoints occur after the count of messages defined by `checkpoint_count` successfully processed for each partition. You may experience reprocessing at most `checkpoint_count` of  when message processing fails.

`Time`, checkpoints occur at fixed time interval specified by `checkpoint_interval`. You may experience reprocessing of messages during this time interval when message processing fails.

Default: `RECORD`

    Notes: when consume batch mode is false(default value), `BATCH` checkpoint mode is not invalid.

**_checkpoint-count_**

Effectively only when `checkpoint-mode` is `PARTITION_COUNT`. Decides the amount of message for each partition to do one checkpoint.

Default: `10`

**_checkpoint-interval_**

Effectively only when `checkpoint-mode` is `Time`. Decides The time interval to do one checkpoint.

Default: `5s`

**_max-size_**

The maximum number of events that will be in the list of a message payload when the consumer callback is invoked.

Default: `10`

**_max-wait-time_**

The max time `Duration` to wait to receive a batch of events upto the max batch size before invoking the consumer callback.

Default: `null`

### Error Channels
**_consumer error channel_**

this channel is open by default, you can handle the error message in this way:
```
    // Replace destination with spring.cloud.stream.bindings.input.destination
    // Replace group with spring.cloud.stream.bindings.input.group
    @ServiceActivator(inputChannel = "{destination}.{group}.errors")
    public void consumerError(Message<?> message) {
        LOGGER.error("Handling customer ERROR: " + message);
    }
```

**_producer error channel_**

this channel is not open by default, if you want to open it. You need to add a configuration in your application.properties, like this:
```
spring.cloud.stream.default.producer.errorChannelEnabled=true
```

you can handle the error message in this way:
```
    // Replace destination with spring.cloud.stream.bindings.output.destination
    @ServiceActivator(inputChannel = "{destination}.errors")
    public void producerError(Message<?> message) {
        LOGGER.error("Handling Producer ERROR: " + message);
    }
```

### Batch Consumer Sample

#### Configuration Options
To enable the batch consumer mode, you should add below configuration
```yaml
spring:
  cloud:
    stream:
      bindings:
        consume-in-0:
          destination: {event-hub-name}
          group: [consumer-group-name]
          consumer:
            batch-mode: true
      eventhubs:
        bindings:
          consume-in-0:
            consumer:
              checkpoint:
                mode: BATCH # or MANUAL as needed
              batch:
                max-size: 2 # The default value is 10
                max-wait-time: 1m # Optional, the default value is null
```

#### Consume messages in batches
For checkpointing mode as BATCH, you can use below code to send messages and consume in batches.
```java
    @Bean
public Consumer<List<String>> consume() {
    return list -> list.forEach(event -> LOGGER.info("New event received: '{}'",event));
    }
@Bean
public Supplier<Message<String>> supply() {
    return () -> {
    LOGGER.info("Sending message, sequence " + i);
    return MessageBuilder.withPayload("\"test"+ i++ +"\"").build();
    };
    }
```

For checkpointing mode as MANUAL, you can use below code to send messages and consume/checkpoint in batches.
```java
    @Bean
public Consumer<Message<List<String>>> consume() {
    return message -> {
    for (int i = 0; i < message.getPayload().size(); i++) {
    LOGGER.info("New message received: '{}', partition key: {}, sequence number: {}, offset: {}, enqueued time: {}",
    message.getPayload().get(i),
    ((List<Object>) message.getHeaders().get(EventHubsHeaders.PARTITION_KEY)).get(i),
    ((List<Object>) message.getHeaders().get(EventHubsHeaders.SEQUENCE_NUMBER)).get(i),
    ((List<Object>) message.getHeaders().get(EventHubsHeaders.OFFSET)).get(i),
    ((List<Object>) message.getHeaders().get(EventHubsHeaders.ENQUEUED_TIME)).get(i));
    }

    Checkpointer checkpointer = (Checkpointer) message.getHeaders().get(CHECKPOINTER);
    checkpointer.success()
    .doOnSuccess(success -> LOGGER.info("Message '{}' successfully checkpointed", message.getPayload()))
    .doOnError(error -> LOGGER.error("Exception found", error))
    .subscribe();
    };
    }
@Bean
public Supplier<Message<String>> supply() {
    return () -> {
    LOGGER.info("Sending message, sequence " + i);
    return MessageBuilder.withPayload("\"test"+ i++ +"\"").build();
    };
    }
```
## Troubleshooting
### Logging setting
Please refer to [spring logging document] to get more information about logging.

#### Logging setting examples
- Example: Setting logging level of hibernate
```properties
logging.level.root=WARN
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate=ERROR
```

## Next steps

The following section provide a sample project illustrating how to use the starter.
### More sample code
- [Eventhubs Binder Sample][sample]
- [Eventhubs Multibinders Sample][eventhubs_multibinders_sample]

## Contributing
This project welcomes contributions and suggestions.  Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.microsoft.com.

Please follow [instructions here][contributing_md] to build from source or contribute.

<!-- Link -->
[src]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/spring-cloud-azure-stream-binder-eventhubs/src
[package]: https://mvnrepository.com/artifact/com.azure.spring/azure-spring-cloud-stream-binder-eventhubs
[refdocs]: https://azure.github.io/azure-sdk-for-java/springcloud.html#azure-spring-cloud-stream-binder-eventhubs
[docs]: https://docs.microsoft.com/azure/developer/java/spring-framework/configure-spring-cloud-stream-binder-java-app-azure-event-hub
[sample]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/eventhubs/azure-spring-cloud-stream-binder-eventhubs
[spring logging document]: https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#boot-features-logging
[eventhubs_multibinders_sample]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/eventhubs/azure-spring-cloud-stream-binder-eventhubs/eventhubs-multibinders
[contributing_md]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/CONTRIBUTING.md
[azure_event_hub]: https://azure.microsoft.com/services/event-hubs/
[environment_checklist]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/ENVIRONMENT_CHECKLIST.md#ready-to-run-checklist
[spring_cloud_stream_current_producer_properties]: https://docs.spring.io/spring-cloud-stream/docs/current/reference/html/spring-cloud-stream.html#_producer_properties
[Add azure-spring-cloud-dependencies]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/AZURE_SPRING_BOMS_USAGE.md#add-azure-spring-cloud-dependencies
[kafka_sample]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/eventhubs/azure-spring-cloud-starter-eventhubs-kafka/eventhubs-kafka

#### Spring Cloud Stream Binder for Azure Event Hubs

##### Dependency Setup

##### Configuration

for full configurations, check appendix

##### Basic Usage

##### Samples

#### Spring Cloud Stream Binder for Azure Service Bus

##### Dependency Setup

##### Configuration

for full configurations, check appendix

##### Basic Usage

##### Samples

### Kafka Support (@moary)

Connect to Azure Event Hubs using Kafka libraries

### Redis Support (@moary)

### Resource Manager (@moary)



## Known Issues

1. scary Identity error log 

## Appedix 



### A. Configuration Properties

| Name                                                         | Description                                                  | Default Value |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------- |
| spring.cloud.azure.client.application-id                     | Represents current application and is used for telemetry/monitoring purposes. |               |
| spring.cloud.azure.client.amqp.transport-type                | Transport type for AMQP-based client.                        |               |
| spring.cloud.azure.client.headers                            | Comma-delimited list of headers applied to each request sent with client. |               |
| spring.cloud.azure.client.http.connect-timeout               | Amount of time the request attempts to connect to the remote host and the connection is resolved. |               |
| spring.cloud.azure.client.http.connection-idle-timeout       | Amount of time before an idle connection.                    |               |
| spring.cloud.azure.client.http.logging.allowed-header-names  | Comma-delimited list of whitelisted headers that should be logged. |               |
| spring.cloud.azure.client.http.logging.allowed-query-param-names | Comma-delimited list of whitelisted query parameters.        |               |
| spring.cloud.azure.client.http.logging.level                 | The level of detail to log on HTTP messages.                 |               |
| spring.cloud.azure.client.http.logging.prettyPrintBody       | Whether to pretty print the message bodies.                  |               |
| spring.cloud.azure.client.http.maximum-connection-pool-size  | Maximum connection pool size used by the underlying HTTP client. |               |
| spring.cloud.azure.client.http.read-timeout                  | Amount of time used when reading the server response.        |               |
| spring.cloud.azure.client.http.write-timeout                 | Amount of time each request being sent over the w            |               |
| spring.cloud.azure.credential.client-certificate-password    | Password of the certificate file.                            |               |
| spring.cloud.azure.credential.client-certificate-path        | Path of a PEM certificate file to use when performing service principal authentication with Azure. |               |
| spring.cloud.azure.credential.client-id                      | Client id to use when performing service principal authentication with Azure. |               |
| spring.cloud.azure.credential.client-secret                  | Client secret to use when performing service principal authentication with Azure. |               |
| spring.cloud.azure.credential.managed-identity-client-id     | Client id to use when using managed identity to authenticate with Azure. |               |
| spring.cloud.azure.credential.username                       | Username to use when performing username/password authentication with Azure. |               |
| spring.cloud.azure.credential.password                       | Password to use when performing username/password authentication with Azure. |               |
| spring.cloud.azure.profile.cloud                             | Name of the Azure cloud to connect to.                       |               |
| spring.cloud.azure.profile.environment.active-directory-endpoint |                                                              |               |
| spring.cloud.azure.profile.subscription                      | Subscription id to use when connecting to Azure resources.   |               |
| spring.cloud.azure.profile.tenant-id                         | Tenant id for Azure resources.                               |               |
| spring.cloud.azure.proxy.authentication-type                 | Authentication type used against the proxy.                  |               |
| spring.cloud.azure.proxy.hostname                            | The host of the proxy.                                       |               |
| spring.cloud.azure.proxy.password                            | Password used to authenticate with the proxy.                |               |
| spring.cloud.azure.proxy.port                                | The port of the proxy.                                       |               |
| spring.cloud.azure.proxy.type                                | Type of the proxy.                                           |               |
| spring.cloud.azure.proxy.username                            | Username used to authenticate with the proxy.                |               |
| spring.cloud.azure.proxy.http.non-proxy-hosts                | A list of hosts or CIDR to not use proxy HTTP/HTTPS connections through. |               |
| spring.cloud.azure.retry.backoff.delay                       | Amount of time to wait between retry attempts.               |               |
| spring.cloud.azure.retry.backoff.max-delay                   | Maximum permissible amount of time between retry attempts.   |               |
| spring.cloud.azure.retry.backoff.multiplier                  | Multiplier used to calculate the next backoff delay. If positive, then used as a multiplier for generating the next delay for backoff. |               |
| spring.cloud.azure.retry.http.retry-after-header             | HTTP header, such as Retry-After or x-ms-retry-after-ms, to lookup for the retry delay. |               |
| spring.cloud.azure.retry.http.retry-after-time-unit          | Time unit to use when applying the retry delay.              |               |
| spring.cloud.azure.retry.max-attempts                        | The maximum number of attempts.                              |               |
| spring.cloud.azure.retry.timeout                             | Amount of time to wait until a timeout.                      |               |

### B. Migration Guide from Spring Cloud Azure 3.x to 4.x