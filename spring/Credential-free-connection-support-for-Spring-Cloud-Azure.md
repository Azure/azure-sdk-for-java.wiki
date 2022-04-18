# Problem statement

Support for credential-free connection has become a fundamental principle for Azure, providing a security baseline at the individual service level. We believe aligning on those guidelines will also benefit Spring developers at large.

We do not support credential-free connection for any 3rd party libraries today, and for 1st party libraries where we already have support, documentation and samples are lacking to guide Spring developers to complete their journey. Lack of samples has been one of the top challenges from the Spring Cloud Azure users.

# Scope
The scope to describe credential-free support can be divided into 4 dimensions: 
- Credential-free connection approaches
- Target Azure services to connect to
- Hosting environments
- Developing frameworks in use

The credential free support should cover all user scenarios combined with the above four dimentions, because a developer may want to use a certain Java framework to connect one Azure service without credentials, and he/she may deploy the application on a certain environment for production requirements.

## Credential-free connection approaches
To connect to an Azure service in a credential-free way, the possible approaches include:
- Use **Managed Identities** to obtain Azure AD tokens and then connect to the Azure service with those tokens.
- Store credentials in **Key Vault** and use Key Vault as a property source to load credentials within the application.

## Azure Services
The target Azure services that we should support credential-free connection to include:

| Priority | Azure Service |
|:--:|:--:|
| 0 | SQL Server |
| 0 | MySQL |
| 0 | PostgreSQL |
| 1 | Maria DB |
| 0 | Cosmos DB - SQL |
| 0 | Cosmos DB - MongoDB |
| 0 | Cosmos DB - Cassandra |
| 0 | Redis - JEDIS  |
| 0 | Redis - Lettuce  |
| 0 | Event Hubs - Kafka |
| 0 | Event Hubs - Native |
| 0 | Service Bus - Native |
| 0 | Storage Blobs |
| 0 | Storage Files |
| 0 | Storage Queues |
| 1 | Azure Functions |
| 1 | Event Grid |
| 1 | Elasticsearch |

## Hosting environments
The hosting environments that an application deploys on can be vaiours, we should support configuration of credential-free connection in below environments for each target service.
- Azure VM/VMSS
- Azure Kubernetes Service
- Azure App Services​
- Azure Container Instances
- Azure Spring Cloud​
- Azure Functions

## Developing frameworks
The Java frameworks to support are scoped with Spring eco-system.

# User scenarios
To achieve credential-free connection, developers can use approaches of **Managed Identities** and **Key Vault** as claimed above, the user stories are introduced on the basis of credential-free approaches.

## Managed Identities
For the approach of Managed Identities, the user scenarios should cover all combinations with the above developing frameworks, hosting environments and Azure services that support Azure AD authentication. For each case, developers are able to know:
1. How to create and configure Managed Identities for different hosting environments:
   
   Operations to create and configure Managed Identities can be different according to different Azure hosting services. Each hosting service has published its own MS documentation for guidance, which is placed separately. When developers use the managed-identity credential-free approach, they should be able to find the managed-identity guidance entrances of all hosting services from our credential-free feature documentation.

2. How to configure Managed Identities for their applications which is built with various spring eco-system frameworks and then connect to an Azure service:

   To achieve credential-free connection with Managed Identities, developers shoule be able to configure the Managed Identities to applications which can be built with various spring frameworks towards different Azure services. The user scenarios for each service should cover below cases:
   - With a Spring Cloud Azure library, developers can use any of the mentioned frameworks to configure Managed Identities and connect to the associated Azure service.
   - Developers can find reference documentations for the above library guidance.
   - Developers can find samples to experience the above library with all the supported frameworks. 
   - Developers can find quick-start documentations to remove sorts of credentials from an existing application, and transform to credential-free application via Managed Identities.

## Key Vault
For the approach of Key Vault, the user scenarios should cover all combinations with the above developing frameworks, hosting environments and Azure services. For each case, developers can know that how they should store credentials in Key Vault, and how to connect to Key Vault with Managed Identities when the application is hosting on different environments.

Therefore, for above cases, developers are able to refer to a collection of samples which shows:
1. when storing credentials in Key Vault, what credentials and secret names should be set towards different spring projects and target services
2. how developers can create and configure Managed Identites for differenct hosting environments
3. how developers can leverage Managed Identities to connect to Key Vault via `spring-cloud-azure-starter-keyvault-secrets`

Besides, when developers need to remove credentials from their existing applications, they should be able to refer to quick-start documentations to help transform to credential-free applications via Key Vault.

| Credential-free Approaches | Spring Projects  | Azure Services | Library Ready | Referece Doc Ready | Quickstart Ready | Sample Ready | Key Vault Secret Name | Credential Type |
|:--:|--|--|:--:|:--:|:--:|:--:|:--:|:--:|
| Managed Identities | Spring Kafka | Event Hubs for Kafka | Yes | No | No | No | N/A | N/A |
| Managed Identities | Spring Integration Kafka | Event Hubs for Kafka | Yes | No | No | No | N/A | N/A |
| Managed Identities | Spring Cloud Stream Binder Kafka | Event Hubs for Kafka | Yes | No | No | No | N/A | N/A |
| Managed Identities | Spring Boot Starter for Event Hubs clients | Event Hubs | Yes | Yes | N/A | No | N/A | N/A |
| Managed Identities | Spring Integration support for Event Hubs | Event Hubs | Yes | Yes | No | No | N/A | N/A |
| Managed Identities | Spring Cloud Stream Binder support for Event Hubs | Event Hubs | Yes | Yes | No | No | N/A | N/A |
| Managed Identities | Spring Boot Starter for Service Bus clients | Service Bus | Yes | Yes | N/A | No | N/A | N/A |
| Managed Identities | Spring Integration support for Service Bus | Service Bus | Yes | Yes | No | No | N/A | N/A |
| Managed Identities | Spring Cloud Stream Binder support for Service Bus | Service Bus | Yes | Yes | No | No | N/A | N/A |
| Managed Identities | Spring JMS support for Service Bus | Service Bus | No | No | No | No | N/A | N/A |
| Managed Identities | Spring Boot Starter for Service Blobs clients | Service Blobs | Yes | Yes | N/A | No | N/A | N/A |
| Managed Identities | Spring Resource Support for Storage Blobs clients | Storage Blobs | Yes | Yes | No | No | N/A | N/A |
| Managed Identities | Spring Boot Starter for Storage Queues clients | Storage Queues | Yes | Yes | N/A | No | N/A | N/A |
| Managed Identities | Spring Integration Support for Storage Queues clients | Storage Queues | Yes | Yes | No | No | N/A | N/A |
| Key Vault | Spring Kafka | Event Hubs for Kafka | Yes | Yes | No | No |  |  |
| Key Vault | Spring Integration Kafka | Event Hubs for Kafka | Yes | Yes | No | No |  |  |
| Key Vault | Spring Cloud Stream Binder Kafka | Event Hubs for Kafka | Yes | Yes | No | No |  |  |
| Key Vault | Spring Boot Starter for Event Hubs clients | Event Hubs | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Integration support for Event Hubs | Event Hubs | Yes | Yes | No | No |  |  |
| Key Vault | Spring Cloud Stream Binder support for Event Hubs | Event Hubs | Yes | Yes | No | No |  |  |
| Key Vault | Spring Boot Starter for Service Bus clients | Service Bus | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Integration support for Service Bus | Service Bus | Yes | Yes | No | No |  |  |
| Key Vault | Spring Cloud Stream Binder support for Service Bus | Service Bus | Yes | Yes | No | No |  |  |
| Key Vault | Spring JMS support for Service Bus | Service Bus | Yes | Yes | No | No |  |  |
| Key Vault | Spring Boot Starter for Storage Blobs clients | Service Blobs | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Resource Support for Storage Blobs clients | Storage Blobs | Yes | Yes | No | No |  |  |
| Key Vault | Spring Boot Starter for Storage Files clients | Service Files | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Resource Support for Storage Files clients | Storage Files | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Boot Starter for Storage Queues clients | Storage Queues | Yes | Yes | N/A | No |  |  |
| Key Vault | Spring Integration Support for Storage Queues clients | Storage Queues | Yes | Yes | No | No |  |  |

# Exit criteria
1. For each user scenario of Managed Identities credential-free approach, the final output should cover:
   - a collection of managed-identity guidance documentations from all the supported hosting services
   - a collection of Spring Cloud Azure libraries supporting using Managed Identities to connect to different Azure services via different spring projects
   - a collection of reference documentations introducing the above libraries
   - a collection of sample projects showing how to leverage the above libraries
   - a collection of quick-start documentations to guide migration to credential-free applications with Managed Identities
2. For each user scenario of Key Vault credential-free approach, the final output should cover:
   - a collection of samples to leverage Key Vault for credential-free connection for each scenarios
   - a collection of quick-start documentations to guide migration to credential-free applications with Key Vault