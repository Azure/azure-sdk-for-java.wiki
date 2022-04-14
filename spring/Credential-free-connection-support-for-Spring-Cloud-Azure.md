# Problem statement

Support for credential-free connection has become a fundamental principle for Azure, providing a security baseline at the individual service level. We believe aligning on those guidelines will also benefit Spring developers at large.

We do not support credential-free connection for any 3rd party libraries today, and for 1st party libraries where we already have support, documentation and samples are lacking to guide Spring developers to complete their journey. Lack of samples has been one of the top challenges from the Spring Cloud Azure users.

# Scope
The scope to describe credential-free support can be divided into 4 dimensions: 
- Credential-free connection solutions
- Target Azure services to connect to
- Hosting environments
- Developing frameworks in use

The credential free support should cover all user scenarios combined with the above four dimentions, because a developer may want to use a certain Java framework to connect one Azure service without credentials, and he/she may deploy the application on a certain environment for production requirements.

## Credential-free connection solutions
To connect to an Azure service in a credential-free way, the possible solutions include:
- Use **Managed Identities** to obtain Azure AD tokens and then connect to the Azure service with those tokens.
- Store credentials in **Key Vault** and use Key Vault as a property source to load credentials within the application.

## Azure Services
The target Azure services that we should support credential-free connection to include:

| Priority | Azure Service |
|--|--|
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

# User stories
To achieve credential-free connection, developers can use solutions of **Managed Identities** and **Key Vault** as claimed above, the user stories are introduced on the basis of credential-free solutions.

## Managed Identities
For the solution of Managed Identities, the user scenarios should cover all combinations with the above developing frameworks, hosting environments and Azure services that support Azure AD authentication. For each case, developers are able to know 
1. how to create and configure Managed Identities for different hosting environments
2. how to configure Managed Identities for their applications which is built with various spring eco-system frameworks and then connect to an Azure service.

### Create and configure Managed Identities for hosting environments
Operations to create and configure Managed Identities can be different according to different Azure hosting services. Each hosting service has published its own MS documentation for guidance, which is placed separately. When developers use the managed-identity credential-free solution, they should be able to find the managed-identity guidance of all hosting services from our credential-free feature documentation.

We need to collect the above MS documentations and display to developers in the feature's reference documentaion.

### Configure Managed Identities based on Azure services and spring eco-system
To achieve credential-free connection with Managed Identities, developers shoule be able to configure the managed identities to applications which can be built with various spring frameworks towards different Azure services.

#### Event Hubs - Kafka
For credential free support of Event Hubs for Apache Kafka, the developing frameworks to support include: 
- spring Kafka
- spring integration support for Kafka
- spring cloud stream binder support for Kafka

#### Event Hubs
For credential free support of Event Hubs, the developing frameworks to support include: 
- Autoconfiguration for Event Hubs raw clients
- spring integration support for Event Hubs
- spring cloud stream binder support for Event Hubs

#### Service Bus
For credential free support of Service Bus, the developing frameworks to support include: 
- Autoconfiguration for Service Bus raw clients
- spring integration support for Service Bus
- spring cloud stream binder support for Service Bus
- spring jms support for Service Bus (pending for discussion)

#### Storage Blobs
For credential free support of Storage Blobs, the developing frameworks to support include: 
- Autoconfiguration for Storage Blobs raw clients
- spring resource support for Storage Blobs

#### Storage Files
For credential free support of Storage Files, the developing frameworks to support include: 
- Autoconfiguration for Storage Files raw clients
- spring resource support for Storage Files

#### Storage Queues
For credential free support of Storage Queues, the developing frameworks to support include: 
- Autoconfiguration for Storage Queues raw clients
- spring integration support for Storage Queues

The user scenarios for each service should cover below cases:
1. With a Spring Cloud Azure library, developers can use any of the mentioned frameworks to configure Managed Identities and connect to the associated Azure service.
2. Developers can find reference documentations for the above library guidance.
3. Developers can find samples to experience the above library with all the supported frameworks. 
4. Developers can find quick-start documentations to remove sorts of credentials from an existing application, and transform to credential-free application via Managed Identities.

## Key Vault
For the solution of Key Vault, the user scenarios should cover all combinations with the above developing frameworks, hosting environments and Azure services. For each case, developers can know that when hosting an application on different environments, how they can leverage Key Vault to load and configure credentials to their applications, where the application can be built with various spring projects.

To guide developers to leverage Key Vault for credential-free connection, we need to establish a collection of samples for each scenarios. Samples are aimed to show
1. creating and configuring Managed Identites for differenct hosting environments (this is overlapped with the Managed Identities solution， thus could reuse the same content.)
2. leveraging Managed Identities to connect to Key Vault via `spring-cloud-azure-starter-keyvault-secrets`
3. loading necessary properties as credentials according to different spring frameworks in use
4. connecting to different Azure services

Besides, we can provide quick-start documentations to help developers remove sorts of credentials from an existing application, and transform to credential-free application via Key Vault.

# Exit criteria
1. For each user scenario of Managed Identities credential-free solutions, the final output should cover:
   - a collection of managed-identity guidance documentations from all the supported hosting services
   - a collection of Spring Cloud Azure libraries supporting using Managed Identities to connect to different Azure services via different spring projects
   - a collection of reference documentations introducing the above libraries
   - a collection of sample projects showing how to leverage the above libraries
   - a collection of quick-start documentations to guide migration to credential-free applications with Managed Identities
2. For each user scenario of Key Vault credential-free solutions, the final output should cover:
   - a collection of samples to leverage Key Vault for credential-free connection for each scenarios
   - a collection of quick-start documentations to guide migration to credential-free applications with Key Vault