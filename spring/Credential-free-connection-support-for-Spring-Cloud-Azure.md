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
- Use **Managed Identities** to obtain Azure AD tokens and then connect to the Azure service with those tokens, the types of Managed Identities to support include system assigned ones and user assigned ones.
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
   
   Operations to create and configure Managed Identities can be different towards the Azure hosting services and the identity types. Each hosting service has published its own MS documentation for guidance, which is placed separately. When developers use the managed-identity credential-free approach, they should be able to find the managed-identity guidance entrances of all hosting services from our credential-free reference documentation.

2. How to configure Managed Identities for their applications which is built with various spring eco-system frameworks and then connect to an Azure service:

   To achieve credential-free connection with Managed Identities, developers shoule be able to configure the Managed Identities to applications which can be built with various spring frameworks towards different Azure services. The user scenarios for each service should cover below cases:
   - With a Spring Cloud Azure Managed Identities OAuth2 library, developers can use any of the supported spring projects to configure Managed Identities and connect to the associated Azure service.
   - Developers can find reference documentations of the above library for guidance of feature introduction, working principle and supported configuration.
   - Developers can find samples to experience how to use the above library to set up an application connecting to Azure services with Managed Identities. 
   - Developers can find quick-start documentations helping remove credentials from an existing application, and transform to credential-free application via Managed Identities.

## Key Vault
For credential-free connection with Key Vault, the user scenarios should cover all combinations with the above developing frameworks, hosting environments and Azure services. For each case, developers can find `samples` to learn about:
1. how they should store credentials in Key Vault, including what credentials and secret names should be set towards different spring projects and target services
2. how they can create and configure Managed Identites used for Key Vault connection in differenct hosting environments
3. how they can leverage Managed Identities to connect to Key Vault via `spring-cloud-azure-starter-keyvault-secrets`

Besides, when developers need to remove credentials from their existing applications, they should be able to refer to `quick-start` documentations to help transform to credential-free applications via Key Vault.

# Exit criteria
In a nutshell, we need to provide below resources to guide developers for each user scenario:
1. Managed Identities:
   - a collection of managed-identity configuration documentations from all the supported hosting services
   - a collection of Spring Cloud Azure libraries enabling Managed Identities OAuth to connect to different Azure services
   - a collection of reference documentations introducing the feature description, working principle and supported configuration of the above libraries
   - a collection of quick-start documentations to guide how to remove Azure services' credentials from applications building with various spring projects and migrate to using Managed Identities
   - a collection of sample projects leveraging the above libraries to set up applications connecting to the target services using Managed Identities based on different spring projects 
2. Key Vault:
   - a collection of quick-start documentations to guide how to remove Azure services' credentials from applications building with various spring projects and migrate to using Key Vault
   - a collection of sample projects setting up applications leveraging Key Vault to connect the target services 

## Delivery Resource Lists

The final deliveries should include:
1. Library:
<table>
    <tr>
        <td>Resource type</td>
        <td>Description</td>
    </tr>
    <tr>
        <td rowspan="5">Spring Cloud Azrue Library</td>
        <td>A spring cloud azure library capable of enabling Managed Identities OAuth for spring ecosystems for Kafka</td>
    </tr>
    <tr>
        <td>A spring cloud azure library capable of enabling Managed Identities OAuth for SQL Server</td>
    </tr>
    <tr>
        <td>A spring cloud azure library capable of enabling Managed Identities OAuth for MySQL</td>
    </tr>
    <tr>
        <td>A spring cloud azure library capable of enabling Managed Identities OAuth for PostgreSQL</td>
    </tr>
    <tr>
        <td>A spring cloud azure library capable of enabling Managed Identities OAuth for Cosmos DB for SQL</td>
    </tr>
</table>

2. Reference documentaion:
<table>
    <tr>
        <td>Resource type</td>
        <td>Description</td>
    </tr>
    <tr>
        <td rowspan="5">Reference documentation</td>
        <td>A documentation introducing the spring cloud azure library of Managed Identities OAuth Kafka, including feature description, working principle, supported configuration</td>
    </tr>
    <tr>
        <td>A documentation introducing the spring cloud azure library of Managed Identities OAuth SQL Server, including feature description, working principle, supported configuration</td>
    </tr>
    <tr>
        <td>A documentation introducing the spring cloud azure library of Managed Identities OAuth MySQL, including feature description, working principle, supported configuration</td>
    </tr>
    <tr>
        <td>A documentation introducing the spring cloud azure library of Managed Identities OAuth PostgreSQL, including feature description, working principle, supported configuration</td>
    </tr>
    <tr>
        <td>A documentation introducing the spring cloud azure library of Managed Identities OAuth Cosmos DB for SQL, including feature description, working principle, supported configuration</td>
    </tr>
</table>

3. Quick-start documentation:
<table>
    <tr>
        <td>Resource type</td>
        <td>Approach</td>
        <td>Description</td>
    </tr>
    <tr>
        <td rowspan="23">Quick-start documentation</td>
        <td rowspan="9">Managed Identities</td>
        <td>A quick-start introducing how to migrate a spring/spring integration/spring cloud stream binder Kafka application to using Managed Identities from using connection string to connect to Event Hubs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration/spring cloud stream binder Event Hubs application to using Managed Identities from using connection string to connect to Event Hubs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration/spring cloud stream binder Service Bus application to using Managed Identities from using connection string to connect to Service Bus</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring resource Storage Blobs application to using Managed Identities from using connection string to connect to Storage Blobs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration Storage Queues application to using Managed Identities from using connection string to connect to Storage Queues</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Managed Identities from using username/password to connect to SQL Server</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Managed Identities from using username/password to connect to MySQL</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Managed Identities from using username/password to connect to PostgreSQL</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Managed Identities from using primary key to connect to Cosmos DB for SQL</td>
    </tr>
    <tr>
        <td rowspan="14">Key Vault</td>
        <td>A quick-start introducing how to migrate a spring/spring integration/spring cloud stream binder kafka application to using Key Vault from using connection string to connect to Event Hubs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration/spring cloud stream binder Event Hubs application to using Key Vault from using connection string to connect to Event Hubs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration/spring cloud stream binder Service Bus application to using Key Vault from using connection string to connect to Service Bus</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring resource Storage Blobs application to using Key Vault from using connection string to connect to Storage Blobs</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring integration Storage Queues application to using Key Vault from using connection string to connect to Storage Queues</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring boot/spring resource Storage Files application to using Key Vault from using connection string to connect to Storage Files</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Key Vault from using username/password to connect to SQL Server</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Key Vault from using username/password to connect to MySQL</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Key Vault from using username/password to connect to PostgreSQL</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data jdbc/spring data jpa application to using Key Vault from using primary key to connect to Cosmos DB for SQL</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data MongoDB application to using Key Vault from using connection string to connect to Cosmos DB for MongoDB</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data Cassandra application to using Key Vault from using username/password to connect to Cosmos DB for Cassandra</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data Redis application to using Key Vault from using access key to connect to Redis for JEDIS</td>
    </tr>
    <tr>
        <td>A quick-start introducing how to migrate a spring data Redis application to using Key Vault from using access key to connect to Redis for Lettuce</td>
    </tr>
</table>

4. Samples:
<table>
    <tr>
        <td>Resource type</td>
        <td>Approach</td>
        <td>Target service</td>
        <td>Description</td>
    </tr>
    <tr>
        <td rowspan="48">Quick-start documentation</td>
        <td rowspan="21">Managed Identities</td>
        <td rowspan="3">Event Hubs for Kafka</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring Kafka</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring integration Kafka</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring cloud stream binder Kafka</td>
    </tr>
    <tr>
        <td rowspan="3">Event Hubs</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring boot Event Hubs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring integration Event Hubs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Event Hubs with Managed Identities via spring cloud stream binder Event Hubs</td>
    </tr>
    <tr>
        <td rowspan="3">Service Bus</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Service Bus with Managed Identities via spring boot Service Bus</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Service Bus with Managed Identities via spring integration Service Bus</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Service Bus with Managed Identities via spring cloud stream binder Service Bus</td>
    </tr>
    <tr>
        <td rowspan="2">Storage Blobs</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Storage Blobs with Managed Identities via spring boot Storage Blobs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Storage Blobs with Managed Identities via spring resource Storage Blobs</td>
    </tr>
    <tr>
        <td rowspan="2">Storage Queues</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Storage Queues with Managed Identities via spring boot Storage Queues</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Storage Queues with Managed Identities via spring integration Storage Queues</td>
    </tr>
    <tr>
        <td rowspan="2">SQL Server</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to SQL Server with Managed Identities via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to SQL Server with Managed Identities via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">MySQL</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to MySQL with Managed Identities via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to MySQL with Managed Identities via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">PostgreSQL</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to PostgreSQL with Managed Identities via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to PostgreSQL with Managed Identities via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">Cosmos DB for SQL</td>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Cosmos DB for SQL with Managed Identities via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Spring Cloud Azure Managed Identity OAuth2 library to connect to Cosmos DB for SQL with Managed Identities via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="27">Key Vault</td>
        <td rowspan="3">Event Hubs for Kafka</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs via spirng Kafka</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs via spring integration Kafka</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs via spring cloud stream binder Kafka</td>
    </tr>
    <tr>
        <td rowspan="3">Event Hubs</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs via spring boot Event Hubs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs spring integration Event Hubs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Event Hubs spring cloud stream binder Event Hubs</td>
    </tr>
    <tr>
        <td rowspan="3">Service Bus</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Service Bus via spring boot Service Bus</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Service Bus via spring integration Service Bus</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Service Bus via spring cloud stream binder Service Bus</td>
    </tr>
    <tr>
        <td rowspan="2">Storage Blobs</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Blobs via spring resource Storage Blobs</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Blobs via spring resource Storage Blobs</td>
    </tr>
    <tr>
        <td rowspan="2">Storage Queues</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Queues via spring boot Storage Queues</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Queues via spring integration Storage Queues</td>
    </tr>
    <tr>
        <td rowspan="2">Storage Queues</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Files via spring boot Storage Files</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Storage Files via spring resource Storage Files </td>
    </tr>
    <tr>
        <td rowspan="2">SQL Server</td>
        <td>A sample project illustrating the usage of Key Vault to connect to SQL Server via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to SQL Server via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">MySQL</td>
        <td>A sample project illustrating the usage of Key Vault to connect to MySQL via spring data jdbc</td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to MySQL via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">PostgreSQL</td>
        <td>A sample project illustrating the usage of Key Vault to connect to PostgreSQL via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to PostgreSQL via spring data jpa</td>
    </tr>
    <tr>
        <td rowspan="2">Cosmos DB for SQL</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Cosmos DB for SQL via spring data jdbc </td>
    </tr>
    <tr>
        <td>A sample project illustrating the usage of Key Vault to connect to Cosmos DB for SQL via spring data jpa</td>
    </tr>
    <tr>
        <td>Cosmos DB for MongoDB</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Cosmos DB for MongoDB via spring data MongoDB</td>
    </tr>
    <tr>
        <td>Cosmos DB for Cassandra</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Cosmos DB for Cassandra via spring data Cassandra</td>
    </tr>
    <tr>
        <td>Redis for JEDIS</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Redis for JEDIS via spring data Redis</td>
    </tr>
    <tr>
        <td>Redis for Lettuce</td>
        <td>A sample project illustrating the usage of Key Vault to connect to Redis for Lettuce via spring data Redis</td>
    </tr>
</table>

## Delivery Resource Status

<table>
    <tr>
        <td>Credential-free Approaches</td>
        <td>Spring Projects</td>
        <td>Azure Services</td>
        <td>Library Ready</td>
        <td>Ref-doc Ready</td>
        <td>Quick-start Ready</td>
        <td>Sample Ready</td>
    </tr>
    <tr>
        <td rowspan="21">Managed Identities</td>
        <td>Spring Kafka</td>
        <td rowspan="3">Event Hubs for Kafka</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="3">Event Hubs</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="4">Service Bus</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="2">Storage Blobs</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Resource</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="2">Storage Queues</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">SQL Server</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">MySQL</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">PostgreSQL</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">Cosmos DB for SQL</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td rowspan="27">Key Vault</td>
        <td>Spring Kafka</td>
        <td rowspan="3">Event Hubs for Kafka</td>
        <td >Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="3">Event Hubs</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="4">Service Bus</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Cloud Stream</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="2">Storage Blobs</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Resource</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="2">Storage Files</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Resource</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Boot Autoconfiguration</td>
        <td rowspan="2">Storage Queues</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Integration</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">SQL Server</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">MySQL</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">PostgreSQL</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JDBC</td>
        <td rowspan="2">Cosmos DB for SQL</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data JPA</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data MongoDB</td>
        <td>Cosmos DB for MongoDB</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data Cassandra</td>
        <td>Cosmos DB for Cassandra</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data Redis</td>
        <td>Redis for JEDIS</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Spring Data Redis</td>
        <td>Redis for Lettuce</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>No</td>
    </tr>
</table>

