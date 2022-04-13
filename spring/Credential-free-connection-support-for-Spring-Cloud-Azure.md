# Problem statement

Support for managed identity has become a fundamental principle for Azure, providing a security baseline at the individual service level. We believe aligning on those guidelines will also benefit Spring developers at large.

We do not support credential-free connection for any 3rd party libraries today, and for 1st party libraries where we already have support, documentation and samples are lacking to guide Spring developers to complete their journey. Lack of samples has been one of the top challenges reported in the [Nov 2021 Java on Azure E2E](https://microsoft.sharepoint.com/:p:/t/JavaonAzureE2EExperiences/ESKPSPGqa-9LvjyPUcQLXewBjzNLtMWDSEHUtPkKFi3yDQ?e=k98h4f) report.

# Scope
The scope to describe credential-free support can be divided into 4 dimensions: types of credential-free connection, the target Azure service to connect to, the running environment and the developing framework in use.

The credential free support should cover all user scenarios combined with the above four dimentions, because a developer may want to use a certain Java framework to connect one Azure service without credentials, and he may deploy the application on a certain environment for production requirements.

## Credential-free connection
To connect to an Azure service in a credential-free way, the possible solutions include:
- use **Managed Identities** to obtain Azure AD tokens and then connect to the Azure service with those tokens.
- store credentials in **Key Vault** and use Key Vault as a property source to load credentials within the application.


## Azure Service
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

## Running environment
The running environments that an application deploys on can be vaiours, we should support configuration of credential-free connection in below environments for each target service.
- VM/VMSS
- Azure Kubernetes Service
- App Services​
- Azure Container Instances
- Azure Spring Cloud​

## Developing framework
The developing framework to use to build an application project is various according to different Azure services and running environments, this factor will be specifically introduced in each service's user scenarios.

# User stories
Since scoping for credential-free support includes multiple factors, the user stories is introduced based on the target services, describing each user scenarios in detail.

## Event Hubs - Kafka
For credential free support of Event Hubs for Apache Kafka, the developing frameworks to support include: spring Kafka, spring integration Kafka and spring cloud stream Kafka frameworks.

### User scenarios
The user scenarios should cover all combinations with the developing frameworks, running environments and credential-free solutions.
[[/spring/design-docs/resources/credential-free-kafka.png]]

Taking Azure Spring Cloud as an example, the scenarios should include:
- When running an applicaiton on **Azure Spring Cloud**, developers are able to connect to Azure Event Hubs with **Managed Identities** using the library of `spring-kafka` or `spring-integration-kafka` or `spring-cloud-stream-binder-kafka`.
- When running an applicaiton on **Azure Spring Cloud**, developers are able to connect to **Azure Key Vault** with Managed Identities to fetch Event Hubs credentials and then connect to Event Hubs with the library of `spring-kafka` or `spring-integration-kafka` or `spring-cloud-stream-binder-kafka`.

# Exit criteria

For each user scenario, we should support the credential-free feature in our own libraries or publish a new library if needed. And publish the reference documentation to introduce the feature for credential-free connection support, and a sample project about how to use.