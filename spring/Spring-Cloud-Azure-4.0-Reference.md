# Spring Cloud Azure 4.0 Reference



[TOC]

## Preface

Spring Cloud Azure offers a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

## What's New in 4.0 since 3.10.x

This section covers the changes made from version 3.10 to version 4.0.0-beta.1. 

### Unified Branding and Development Experience

1. Unified project name will make it easier for developers or users to get started with the libraries.
2. Artifact ids are unified and renamed according to related Spring projects, make it easier to locate the libraries you need.
3. Properties are unified to provide a consistent development experience.

### Single BOM Makes Dependency Management Easier

Merged two dependency BOMs into one made dependency management much easier.

### More Flexible and Secure Authentication

1. Managed Identity supported for first party Azure SDKs, which enables building credential-free applications.
2. Credential chain enabled by default, will find credentials from running environment, in the order of application properties, environment variables, managed identity, Intellij IDEA, Visual Studio Code, Azure CLI, and Azure PowerShell. It will provide better development experience. 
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

Spring Cloud Azure Starters are a set of convenient dependency descriptors to include in your application. It boosts your Spring Boot application development with Azure services. For example, if you want to get started using Spring and Azure Cosmos DB for data persistence, include the `spring-cloud-azure-starter-cosmos` dependency in your project.

#### Production Ready Support

Starter for using Spring Boot’s Actuator which provides production ready features to help you monitor and manage your application

Actuator endpoints let you monitor and interact with your application. `Spring Boot Actuator` provides the infrastructure required for actuator endpoints.

This module extends the `Spring Boot Actuator` module and provides the actuating support for Azure services.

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

Spring Cloud Azure Starters are a set of convenient dependency descriptors to include in your application. Each starter contains all the dependencies and transitive dependencies needed to begin using their corresponding Spring Cloud Azure module. It boosts your Spring Boot application development with Azure services.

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
| spring-cloud-azure-starter-stream-servicebus | Starter for using Azure Service Bus and Spring Cloud Stream Binder |

### Learning Spring Cloud Azure

#### Sample Applications

https://github.com/Azure-Samples/azure-spring-boot-samples

## Reference

### Configuration

Most of Azure Service SDKs could divide into two categories by transport type, HTTP-based and AMQP-based. There are properties that are common to all SDKs such as authentication principals and Azure environment settings. Or common to all HTTP-based clients, such as setting logging level to log http requests and responses. In Spring Cloud Azure 4.0 we added five common categories of configuration properties, which could be specified to each Azure service.

| Prefix                                           | Description                                                  |
| ------------------------------------------------ | ------------------------------------------------------------ |
| spring.cloud.azure.*\<azure-service>*.client     | To configure the transport clients underneath one Azure service SDK. |
| spring.cloud.azure.*\<azure-service>*.credential | To configure how to authenticate with Azure Active Directory for one Azure service SDK.. |
| spring.cloud.azure.*\<azure-service>*.profile    | To configure the Azure cloud environment one Azure service SDK. |
| spring.cloud.azure.*\<azure-service>*.proxy      | To configure the proxy options for one Azure service SDK.    |
| spring.cloud.azure.*\<azure-service>*.retry      | To configure the retry options apply to one Azure service SDK. |

There are some properties that could be shared among different Azure services, for example using the same service principal to access Azure Cosmos DB and Azure Event Hubs. Spring Cloud Azure 4.0 allows developers to define properties that apply to all Azure SDKs in the namespace `spring.cloud.azure`. 

| Prefix                        | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| spring.cloud.azure.client     | To configure the transport clients apply to all Azure SDKs by default. |
| spring.cloud.azure.credential | To configure how to authenticate with Azure Active Directory for all Azure SDKs by default. |
| spring.cloud.azure.profile    | To configure the Azure cloud environment for all Azure SDKs by default. |
| spring.cloud.azure.proxy      | To configure the proxy options apply to all Azure SDK clients by default. |
| spring.cloud.azure.retry      | To configure the retry options apply to all Azure SDK clients by default. |

Please note that properties configured under each Azure service will override the global configurations.

The configuration properties' prefixes have been unified to `spring.cloud.azure` namespace since Spring Cloud Azure 4.0, it will make configuration properties more consistent and configuring it in a more intuitive way. Here's a quick review of the prefixes of supported Azure services.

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
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-starter-actuator</artifactId>
    </dependency>
  </dependencies>
</project>
```

#### Enable Health Indicator

 for Cosmos DB, add `management.health.azure-cosmos.enabled=true` to application.yaml.

```yml
management.health.azure-cosmos.enabled: true
```

// TODO add table for all servcies

> Warning: Call `http://{hostname}:{port}/actuator/health/cosmos` to get the Cosmos DB health info. **Please note**: it will calculate [RUs](https://docs.microsoft.com/azure/cosmos-db/request-units).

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

spring-cloud-azure-starter-keyvault-secrets adds Azure Key Vault as one of the Spring PropertySource, so secrets stored in Azure Key Vault could be easily used and conveniently accessed like other externalized configuration property, e.g. properties in files.

#### Dependency Setup
```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-starter-keyvault-secrets</artifactId>
    </dependency>
  </dependencies>
</project>
```

#### Configuration
```yml
spring:
  cloud:
    azure:
      tenant-id: put-your-tenant-id-here
      client-id: put-your-client-id-here
      client-key: put-your-client-key-here
      keyvault:
        secret:
          # TODO
```

#### Basic Usage

#### Samples
```java
@SpringBootApplication
public class KeyVaultSample implements CommandLineRunner {

    @Value("${your-property-name}")
    private String mySecretProperty;

    public static void main(String[] args) {
        SpringApplication.run(KeyVaultSample.class, args);
    }

    @Override
    public void run(String... args) {
        System.out.println("property your-property-name value is: " + mySecretProperty);
    }
}
```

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

```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-integration-eventhubs</artifactId>
    </dependency>
  </dependencies>
</project>
```

##### Configuration


for full configurations, check appendix

##### Basic Usage

##### Samples
Please refer to this [sample project](https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/eventhubs/azure-spring-integration-sample-eventhubs) to learn how to use Event Hubs integration.

#### Spring Integration with Azure Service Bus

##### Dependency Setup

```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-integration-servicebus</artifactId>
    </dependency>
  </dependencies>
</project>
```

##### Configuration

for full configurations, check appendix

##### Basic Usage

##### Samples

**Example: Manually set the partition key for the message**

This example demonstrates how to manually set the partition key for the message in the application.

**Way 1:**
This example requires that `spring.cloud.stream.default.producer.partitionKeyExpression` be set `"'partitionKey-' + headers[<message-header-key>]"`.
```yaml
spring:
  cloud:
    azure:
      servicebus:
        connection-string: [servicebus-namespace-connection-string]
    stream:
      default:
        producer:
          partitionKeyExpression:  "'partitionKey-' + headers[<message-header-key>]"
```
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader("<message-header-key>", "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

> **NOTE:** When using `application.yml` to configure the partition key, its priority will be the lowest.
> It will take effect only when the `ServiceBusMessageHeaders.SESSION_ID`, `ServiceBusMessageHeaders.PARTITION_KEY`, `AzureHeaders.PARTITION_KEY` are not configured.
**Way 2:**
Manually add the partition Key in the message header by code.

*Recommended:* Use `ServiceBusMessageHeaders.PARTITION_KEY` as the key of the header.
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(ServiceBusMessageHeaders.PARTITION_KEY, "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

*Not recommended but currently supported:* `AzureHeaders.PARTITION_KEY` as the key of the header.
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(AzureHeaders.PARTITION_KEY, "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```
> **NOTE:** When both `ServiceBusMessageHeaders.PARTITION_KEY` and `AzureHeaders.PARTITION_KEY` are set in the message headers,
> `ServiceBusMessageHeaders.PARTITION_KEY` is preferred.
**Example: Set the session id for the message**

This example demonstrates how to manually set the session id of a message in the application.

```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(ServiceBusMessageHeaders.SESSION_ID, "Customize session id")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

> **NOTE:** When the `ServiceBusMessageHeaders.SESSION_ID` is set in the message headers, and a different `ServiceBusMessageHeaders.PARTITION_KEY` (or `AzureHeaders.PARTITION_KEY`) header is also set,
> the value of the session id will eventually be used to overwrite the value of the partition key.


#### Spring Integration with Azure Event Hubs

#### Dependency Setup

```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-integration-storage-queue</artifactId>
    </dependency>
  </dependencies>
</project>
```

#### Configuration

for full configurations, check appendix

#### Basic Usage

#### Samples

Please refer to this [sample project](https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/storage/azure-spring-integration-sample-storage-queue) illustrating how to use Storage Queue integration.

### Spring Cloud Stream Support (@gary)

#### Spring Cloud Stream Binder for Azure Event Hubs

##### Dependency Setup
```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-stream-binder-eventhubs</artifactId>
    </dependency>
  </dependencies>
</project>
```

##### Configuration

The binder provides the following configuration options in `application.properties`.

###### Spring Cloud Azure Properties ######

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

###### Common Producer Properties ######

You can use the producer configurations of **Spring Cloud Stream**,
it uses the configuration with the format of `spring.cloud.stream.bindings.<channelName>.producer`.

####### Partition configuration

The system will obtain the parameter `PartitionSupply` to send the message,
the following is the process of obtaining the priority of the partition ID and key:

![Create PartitionSupply parameter process](https://user-images.githubusercontent.com/13167207/142611562-38dfd834-47e6-4b8c-ba7d-b811f88a2821.png)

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

###### Event Hub Producer Properties ######

It supports the following configurations with the format of `spring.cloud.stream.eventhubs.bindings.<channelName>.producer`.

**_sync_**

Whether the producer should act in a synchronous manner with respect to writing messages into a stream. If true, the
producer will wait for a response from Event Hub after a send operation.

Default: `false`

**_send-timeout_**

Effective only if `sync` is set to true. The amount of time to wait for a response from Event Hub after a send operation, in milliseconds.

Default: `10000`

###### Common Consumer Properties ######

You can use the below consumer configurations of **Spring Cloud Stream**,
it uses the configuration with the format of `spring.cloud.stream.bindings.<channelName>.consumer`.

####### Batch Consumer

When `spring.cloud.stream.bindings.<binding-name>.consumer.batch-mode` is set to `true`, all of the received events
will be presented as a `List<?>` to the consumer function. Otherwise, the function will be called with one event at a time.
The size of the batch is controlled by Event Hubs consumer properties `max-size`(required) and `max-wait-time`
(optional); refer to the [below section](#event-hub-consumer-properties) for more information.

**_batch-mode_**

Whether to enable the entire batch of messages to be passed to the consumer function in a `List`.

Default: `False`

###### Event Hub Consumer Properties ######

It supports the following configurations with the format of `spring.cloud.stream.eventhubs.bindings.<channelName>.consumer`.

**_start-position_**

Whether the consumer receives messages from the beginning or end of event hub. if `EARLIEST`, from beginning. If
`LATEST`, from end.

Default: `LATEST`

**_checkpoint-mode_**

The mode in which checkpoints are updated.

`RECORD`, `default` mode. Checkpoints occur after each record is successfully processed by user-defined message
handler without any exception. If you use `StorageAccount` as checkpoint store, this might become bottleneck.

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

The max time `Duration` to wait to receive a batch of events up to the max batch size before invoking the consumer callback.

Default: `null`

for full configurations, check appendix

##### Basic Usage

##### Samples

####### Error Channels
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

####### Batch Consumer Sample

######## Configuration Options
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

######## Consume messages in batches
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

#### Spring Cloud Stream Binder for Azure Service Bus

##### Dependency Setup
```xml
<project>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-dependencies</artifactId>
        <version>4.0.0-beta.1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-stream-binder-servicebus</artifactId>
    </dependency>
  </dependencies>
</project>
```

##### Configuration

The binder provides the following configuration options:

###### Spring Cloud Azure Properties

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
spring.cloud.azure.servicebus.connection-string | Service Bus Namespace connection string | Yes if connection string is used as credential configuration |
spring.cloud.azure.servicebus.namespace | Service Bus Namespace. Auto creating if missing | Yes if service principal or MSI is used as credential configuration. |
spring.cloud.azure.servicebus.transportType | Service Bus transportType, supported value of `AMQP` and `AMQP_WEB_SOCKETS` | No | `AMQP`
spring.cloud.azure.servicebus.retry-Options | Service Bus retry options | No | Default value of AmqpRetryOptions

###### Partition configuration

The system will obtain the parameter `PartitionSupply` to send the message.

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

###### Serivce Bus Queue Producer Properties

It supports the following configurations with the format of `spring.cloud.stream.servicebus.queue.bindings.<channelName>.producer`.

**_sync_**

Whether the producer should act in a synchronous manner with respect to writing messages into a stream. If true, the
producer will wait for a response after a send operation.

Default: `false`

**_send-timeout_**

Effective only if `sync` is set to true. The amount of time to wait for a response after a send operation, in milliseconds.

Default: `10000`

###### Service Bus Queue Consumer Properties

It supports the following configurations with the format of `spring.cloud.stream.servicebus.queue.bindings.<channelName>.consumer`.

**_checkpoint-mode_**

The mode in which checkpoints are updated.

`RECORD`, checkpoints occur after each record successfully processed by user-defined message handler without any exception.

`MANUAL`, checkpoints occur on demand by the user via the `Checkpointer`. You can get `Checkpointer` by `Message.getHeaders.get(AzureHeaders.CHECKPOINTER)`callback.

Default: `RECORD`

**_prefetch-count_**

Prefetch count of underlying service bus client.

Default: `1`

**_maxConcurrentCalls_**

Controls the max concurrent calls of service bus message handler and the size of fixed thread pool that handles user's business logic

Default: `1`

**_maxConcurrentSessions_**

Controls the maximum number of concurrent sessions to process at any given time.

Default: `1`

**_concurrency_**

When `sessionsEnabled` is true, controls the maximum number of concurrent sessions to process at any given time.
When `sessionsEnabled` is false, controls the max concurrent calls of service bus message handler and the size of fixed thread pool that handles user's business logic.

Deprecated, replaced with `maxConcurrentSessions` when `sessionsEnabled` is true and `maxConcurrentCalls` when `sessionsEnabled` is false

Default: `1`

**_sessionsEnabled_**

Controls if is a session aware consumer. Set it to `true` if is a queue with sessions enabled.

Default: `false`

**_requeueRejected_**

Controls if is a message that trigger any exception in consumer will be force to DLQ.
Set it to `true` if a message that trigger any exception in consumer will be force to DLQ.
Set it to `false` if a message that trigger any exception in consumer will be re-queued.

Default: `false`

**_receiveMode_**

The modes for receiving messages.

`PEEK_LOCK`, received message is not deleted from the queue or subscription, instead it is temporarily locked to the receiver, making it invisible to other receivers.

`RECEIVE_AND_DELETE`, received message is removed from the queue or subscription and immediately deleted.

Default: `PEEK_LOCK`

**_enableAutoComplete_**

Enable auto-complete and auto-abandon of received messages.
'enableAutoComplete' is not needed in for RECEIVE_AND_DELETE mode.

Default: `false`
###### Support for Service Bus Message Headers and Properties
The following table illustrates how Spring message headers are mapped to Service Bus message headers and properties.
When create a message, developers can specify the header or property of a Service Bus message by below constants.

For some Service Bus headers that can be mapped to multiple Spring header constants, the priority of different Spring headers is listed.

Service Bus Message Headers and Properties | Spring Message Header Constants | Type | Priority Number (Descending priority)
---|---|---|---
**MessageId** | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.MESSAGE_ID | String | 1
**MessageId** | com.azure.spring.integration.core.AzureHeaders.RAW_ID | String | 2
**MessageId** | org.springframework.messaging.MessageHeaders.ID | UUID | 3
ContentType | org.springframework.messaging.MessageHeaders.CONTENT_TYPE | String | N/A
ReplyTo | org.springframework.messaging.MessageHeaders.REPLY_CHANNEL | String | N/A
**ScheduledEnqueueTimeUtc** | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.SCHEDULED_ENQUEUE_TIME | OffsetDateTime | 1
**ScheduledEnqueueTimeUtc** | com.azure.spring.integration.core.AzureHeaders.SCHEDULED_ENQUEUE_MESSAGE | Integer | 2
TimeToLive | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.TIME_TO_LIVE | Duration | N/A
SessionID | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.SESSION_ID | String | N/A
CorrelationId | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.CORRELATION_ID | String | N/A
To | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.TO | String | N/A
ReplyToSessionId | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.REPLY_TO_SESSION_ID | String | N/A
**PartitionKey** | com.azure.spring.integration.servicebus.converter.ServiceBusMessageHeaders.PARTITION_KEY | String | 1
**PartitionKey** | com.azure.spring.integration.core.AzureHeaders.PARTITION_KEY | String | 2

For full configurations, check appendix

##### Basic Usage

##### Samples
**Example: Manually set the partition key for the message**

This example demonstrates how to manually set the partition key for the message in the application.

**Way 1:**
This example requires that `spring.cloud.stream.default.producer.partitionKeyExpression` be set `"'partitionKey-' + headers[<message-header-key>]"`.
```yaml
spring:
  cloud:
    azure:
      servicebus:
        connection-string: [servicebus-namespace-connection-string]
    stream:
      default:
        producer:
          partitionKeyExpression:  "'partitionKey-' + headers[<message-header-key>]"
```
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader("<message-header-key>", "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

> **NOTE:** When using `application.yml` to configure the partition key, its priority will be the lowest.
> It will take effect only when the `ServiceBusMessageHeaders.SESSION_ID`, `ServiceBusMessageHeaders.PARTITION_KEY`, `AzureHeaders.PARTITION_KEY` are not configured.
**Way 2:**
Manually add the partition Key in the message header by code.

*Recommended:* Use `ServiceBusMessageHeaders.PARTITION_KEY` as the key of the header.
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(ServiceBusMessageHeaders.PARTITION_KEY, "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

*Not recommended but currently supported:* `AzureHeaders.PARTITION_KEY` as the key of the header.
```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(AzureHeaders.PARTITION_KEY, "Customize partirion key")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```
> **NOTE:** When both `ServiceBusMessageHeaders.PARTITION_KEY` and `AzureHeaders.PARTITION_KEY` are set in the message headers,
> `ServiceBusMessageHeaders.PARTITION_KEY` is preferred.
**Example: Set the session id for the message**

This example demonstrates how to manually set the session id of a message in the application.

```java
@PostMapping("/messages")
public ResponseEntity<String> sendMessage(@RequestParam String message) {
    LOGGER.info("Going to add message {} to Sinks.Many.", message);
    many.emitNext(MessageBuilder.withPayload(message)
                                .setHeader(ServiceBusMessageHeaders.SESSION_ID, "Customize session id")
                                .build(), Sinks.EmitFailureHandler.FAIL_FAST);
    return ResponseEntity.ok("Sent!");
}
```

> **NOTE:** When the `ServiceBusMessageHeaders.SESSION_ID` is set in the message headers, and a different `ServiceBusMessageHeaders.PARTITION_KEY` (or `AzureHeaders.PARTITION_KEY`) header is also set,
> the value of the session id will eventually be used to overwrite the value of the partition key.
Please use this `sample` as a reference to learn more about how to use this binder in your project.
- [Service Bus Queue][spring_cloud_stream_binder_service_bus_queue]


### Kafka Support (@moary)

Connect to Azure Event Hubs using Kafka libraries

### Redis Support (@moary)

### Resource Manager (@moary)



## Known Issues

1. scary Identity error log 

## Appendix 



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
[azure_service_bus]: https://azure.microsoft.com/services/service-bus/
[contributing_md]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/CONTRIBUTING.md
[docs]: https://docs.microsoft.com/azure/developer/java/spring-framework/configure-spring-cloud-stream-binder-java-app-with-service-bus
[package]: https://mvnrepository.com/artifact/com.azure.spring/azure-spring-cloud-stream-binder-servicebus-queue
[refdocs]: https://azure.github.io/azure-sdk-for-java/springcloud.html#azure-spring-cloud-stream-binder-servicebus-queue
[sample]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/servicebus/azure-spring-cloud-stream-binder-servicebus-queue
[spring logging document]: https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#boot-features-logging
[spring_cloud_stream_binder_service_bus_multiple_binders]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/servicebus/azure-spring-cloud-stream-binder-servicebus-queue/servicebus-queue-multibinders
[spring_cloud_stream_binder_service_bus_queue]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/servicebus/azure-spring-cloud-stream-binder-servicebus-queue
[spring_cloud_stream_binder_service_bus_topic]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/main/servicebus/azure-spring-cloud-stream-binder-servicebus-topic/servicebus-topic-binder
[spring_integration]: https://spring.io/projects/spring-integration
[src_code]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/spring-cloud-azure-stream-binder-servicebus
[environment_checklist]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/ENVIRONMENT_CHECKLIST.md#ready-to-run-checklist
[Add azure-spring-cloud-dependencies]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/AZURE_SPRING_BOMS_USAGE.md#add-azure-spring-cloud-dependencies
[spring_cloud_stream_current_producer_properties]: https://docs.spring.io/spring-cloud-stream/docs/current/reference/html/spring-cloud-stream.html#_producer_properties