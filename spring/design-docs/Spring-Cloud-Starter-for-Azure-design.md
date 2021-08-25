- [Spring Cloud Starter design](#spring-cloud-starter-design)
    * [1. Dependency relationship](#1-dependency-relationship)
        + [1.1. Typical dependency relationship 1](#11-typical-dependency-relationship-1)
        + [1.2. Typical dependency relationship 2](#12-typical-dependency-relationship-2)
    * [2. Naming conventions](#2-naming-conventions)
        + [2.1. Group id](#21-group-id)
        + [2.2. Artifact id](#22-artifact-id)
        + [2.3. Package name](#23-package-name)
    * [3. Basic functions each starter should contain](#3-basic-functions-each-starter-should-contain)
        + [3.1. Health indicator](#31-health-indicator)
        + [3.2. Metrics](#32-metrics)
        + [3.3. Properties](#33-properties)
            - [3.3.1 Unified configuration](#331-unified-configuration)
            - [3.3.2. Service configuration](#332-service-configuration)
            - [3.3.3. Legacy property support](#333-legacy-property-support)
        + [3.4. Auto Configure](#34-auto-configure)
            - [3.4.1. SyncClient](#341-syncclient)
            - [3.4.1. AsyncClient](#341-asyncclient)





# Spring Cloud Starter design
This document will introduce how to develop a Spring Cloud Starter.

## 1. Dependency relationship

### 1.1. Typical dependency relationship 1
If a starter only depends on spring-boot and spring-framework, it's dependency relationship should be like this:

  <img src="https://user-images.githubusercontent.com/13167207/129681737-c3107a98-735e-4e6a-b864-26673f2637e1.png" alt="The dependency relationship 1">

[Link to dependency relationship 1 source file]

- Placeholder 
  + [service] means Azure Service name, for example: [keyvault].
  + [module] means module name of Azure Service, for example: [certificates]. [module] is optional, it can be skipped when there is no module, or all module can put in one starter.
- Line type
  + Solid line means [transitive-dependencies] 
  + Dashed line means [optional-dependencies].
- Color
  + Red: artifacts come from [spring-projects].
  + Green: artifacts should be created if we want to develop azure-spring-cloud-starter-[service]-[module] 
  + Yellow: azure-sdk libraries, used to call web-api of all kinds of Azure Resources.
- Each artifact's responsibility.
  + spring-cloud-starter-azure-[service]-[module]
    * In normal case, customer should use it. Just like [spring-boot-starter-data-redis]. Example: `spring-cloud-starter-azure-keyvault-secrets`. 
    * It should only contain a `pom.xml`. 
    * It should only depend on spring-cloud-starter-azure and azure-sdk-[service]-[module].
  + spring-cloud-starter-azure
    * Just like `spring-boot-starter`,  this module should only contain a `pom.xml`, too.
  + spring-cloud-azure-autoconfigure
    * Just like `spring-boot-autoconfigure`,  this module should contain a lot of `optional` dependencies. Its main responsibility is to provide `XxxProperties` and `XxxAutoConfiguration`.
  + spring-cloud-azure-[service]-[module]
    * This module should bridge `azure-sdk-[service]-[module]` and `org.springframework.xxx:yyy`, let our customer easier to use `[service]-[module]` in `springframework.xxx`.
  + spring-cloud-azure-core
    * This should put common codes which may used in `spring-cloud-azure-[service]-[module]`s

### 1.2. Typical dependency relationship 2
If a starter depends on other spring modules except spring-boot and spring-framework (such as spring-integration / spring-security), and it needs extra logic to bridge `azure-sdk-[service]-[module]` and `org.springframework.xxx:yyy`, then it's dependency relationship should be like this:

  <img src="https://user-images.githubusercontent.com/13167207/129681141-e70704f5-39ec-4629-abd6-117b3f0ef50f.png" alt="The dependency relationship 2">

[Link to dependency relationship 2 source file]

- Each artifact's responsibility.
  + spring-cloud-azure-[service]-[module]
    * This module should bridge `azure-sdk-[service]-[module]` and `org.springframework.xxx:yyy`, let our customer easier to use `[service]-[module]` in `springframework.xxx`.


## 2. Naming conventions

### 2.1. Group id
  All group-id should be `com.azure.spring`.

### 2.2. Artifact id
  We should contain these artifacts:
  + `spring-cloud-azure-core`
  + `spring-cloud-azure-[service]-[module]`
  + `spring-cloud-azure-autoconfigure`
  + `spring-cloud-starter-azure`
  + `spring-cloud-starter-azure-[service]-[module]`

### 2.3. Package name
  + About `implementation` package

    | Package name             | Should export in `module-info.java` | Allow breaking change when upgrade minor / patch version |
    |--------------------------|-------------------------------------|---------------------------------------------------------|
    | `xxx.implementation.xxx` | No                                  | Yes                                                     |
    | Others                   | Yes                                 | No                                                      |
  + Package name for each module
    * spring-cloud-azure-autoconfigure
      - package name: `com.azure.spring.cloud.autoconfigure.[service].[module]`.
      - package name: `com.azure.spring.cloud.autoconfigure.[service].[module].implementation`.
    * spring-cloud-azure-[service]-[module]
      - package name: `com.azure.spring.cloud.[service].[module]`.
      - package name: `com.azure.spring.cloud.[service].[module].implementation`.

## 3. Basic functions each starter should contain

### 3.1. Health indicator
Hi, @saragluna , could you please enrich this?

### 3.2. Metrics
Hi, @saragluna , could you please enrich this?

### 3.3. Properties
Configuration options of Azure Spring Cloud starters should contain two sources of configuration: One is the unified configuration which apply for all Azure Spring Cloud starters, that is, each starter can use the unified properties for its own features. The other is each starter's specific configuration which only work on one starter. For the auto-configuration of each starter, two configuration properties should be enabled.

#### 3.3.1 Unified configuration
Unified configuration aims to provide all fundamental and common configuration of all Azure SDK clients for each starter, which includes credential, environment, http client, retry options and so on.

The template of unified configuration is: `spring.cloud.azure.<configuration-type>.<configuration-name>`
- Configuration-type is to classify the configuration according to its function, the value should be like `credential`, `environment`, `httpclient` and `retry`.
- Configuration-name is to describe each configuration option, like `client-id` and `authority-host`.

Unified configuration property class is com.azure.spring.autoconfigure.unity.AzureProperties.

#### 3.3.2. Service configuration
For service configuration, it should contain all configurable options of that service's client. We divide service configuration into two parts: one is the fundamental configuration inherited from unified configuration, which allows users to configure them using the service configuration options instead of the unified. The other is specific configurations for that service's own features.

The template of unified configuration is: `spring.cloud.azure.<service-name>.<configuration-type>.<configuration-name>`
- Service-name is the name of an Azure service, e.g., `sericebus`, `storage`...
- Configuration-type is to classify the unified configuration according to its function if needed, the value should be like `credential`, `environment`, `httpclient` and `retry`. For some services' properties, this is unnecessary, e.g., spring.cloud.azure.servicebus.connection-string
- Configuration-name is to describe each configuration option, like `client-id` and `authority-host`.

Service configuration property class should be under each service's configuration package.

#### 3.3.3. Legacy property support
For legacy properties like `azure.<service-name>.<configuration-name>`, we use `EnvironmentPostProcessor` to convert them to the active ones, and then put them into the application environment. When Key Vault secret starter is used, the preceding processor will be executed again after KeyVaultEnvironmentPostProcessor to convert legacy properties load from Key Vault if it exists.

 - Variables in Property class should be boxed. The default value of `Integer` is `null`, and the default value of `int` is 0. We should use `Integer` to know that user is not configured instead of user configured to `0`. @stliu Is this what you mean?

### 3.4. Auto Configure

#### 3.4.1. SyncClient

#### 3.4.1. AsyncClient




[keyvault]: https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts
[certificates]: https://docs.microsoft.com/en-us/azure/key-vault/certificates/about-certificates
[Link to dependency relationship 2 source file]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZmxvd2NoYXJ0IFREIFxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PVxuYXp1cmUtc2RrLXNlcnZpY2UtbW9kdWxlW1wiYXp1cmUtc2RrLVtzZXJ2aWNlXS1bbW9kdWxlXVwiXVxuc3ByaW5nLWNsb3VkLWF6dXJlLXNlcnZpY2UtbW9kdWxlW1wic3ByaW5nLWNsb3VkLWF6dXJlLVtzZXJ2aWNlXS1bbW9kdWxlXVwiXVxuc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUtc2VydmljZS1tb2R1bGVbXCJzcHJpbmctY2xvdWQtc3RhcnRlci1henVyZS1bc2VydmljZV0tW21vZHVsZV1cIl1cblxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PVxuc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmUgLS0-IGF6dXJlLWNvcmVcbnNwcmluZy1jbG91ZC1henVyZS1jb3JlIC0tPiBhenVyZS1pZGVudGl0eVxuc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmUgLS0-IGF6dXJlLXJlc291cmNlbWFuYWdlclxuc3ByaW5nLWNsb3VkLWF6dXJlLXNlcnZpY2UtbW9kdWxlIC0tPiBzcHJpbmctY2xvdWQtYXp1cmUtY29yZVxuc3ByaW5nLWNsb3VkLWF6dXJlLXNlcnZpY2UtbW9kdWxlIC0tPiBhenVyZS1zZGstc2VydmljZS1tb2R1bGVcbnNwcmluZy1jbG91ZC1henVyZS1zZXJ2aWNlLW1vZHVsZSAtLT4gb3JnLnNwcmluZ2ZyYW1ld29yay54eHg6eXl5XG5zcHJpbmctY2xvdWQtYXp1cmUtYXV0b2NvbmZpZ3VyZSAtLi0-IG9yZy5zcHJpbmdmcmFtZXdvcmsuYm9vdDp4eHhcbnNwcmluZy1jbG91ZC1henVyZS1hdXRvY29uZmlndXJlIC0uLT4gb3JnLnNwcmluZ2ZyYW1ld29yazp4eHhcbnNwcmluZy1jbG91ZC1henVyZS1hdXRvY29uZmlndXJlIC0tPiBzcHJpbmctY2xvdWQtYXp1cmUtY29yZVxuc3ByaW5nLWNsb3VkLWF6dXJlLWF1dG9jb25maWd1cmUgLS4tPiBzcHJpbmctY2xvdWQtYXp1cmUtc2VydmljZS1tb2R1bGVcbnNwcmluZy1jbG91ZC1zdGFydGVyLWF6dXJlIC0tPiBzcHJpbmctYm9vdC1zdGFydGVyXG5zcHJpbmctY2xvdWQtc3RhcnRlci1henVyZSAtLT4gc3ByaW5nLWNsb3VkLWF6dXJlLWF1dG9jb25maWd1cmVcbnNwcmluZy1jbG91ZC1zdGFydGVyLWF6dXJlLXNlcnZpY2UtbW9kdWxlIC0tPiBzcHJpbmctY2xvdWQtc3RhcnRlci1henVyZVxuc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUtc2VydmljZS1tb2R1bGUgLS0-IHNwcmluZy1jbG91ZC1henVyZS1zZXJ2aWNlLW1vZHVsZVxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PVxuY2xhc3NEZWYgZ3JlZW4gIGZpbGw6IzlmNlxuY2xhc3NEZWYgcGluayAgIGZpbGw6I0ZGNjlCNFxuY2xhc3NEZWYgeWVsbG93IGZpbGw6I2ZmMFxuXG5jbGFzcyBhenVyZS1zZGstc2VydmljZS1tb2R1bGUsYXp1cmUtY29yZSxhenVyZS1pZGVudGl0eSxhenVyZS1yZXNvdXJjZW1hbmFnZXIgeWVsbG93XG5jbGFzcyBzcHJpbmctY2xvdWQtYXp1cmUtY29yZSxzcHJpbmctY2xvdWQtYXp1cmUtc2VydmljZS1tb2R1bGUsc3ByaW5nLWNsb3VkLWF6dXJlLWF1dG9jb25maWd1cmUsc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUsc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUtc2VydmljZS1tb2R1bGUgZ3JlZW5cbmNsYXNzIG9yZy5zcHJpbmdmcmFtZXdvcms6eHh4LHNwcmluZy1ib290LXN0YXJ0ZXIsb3JnLnNwcmluZ2ZyYW1ld29yay5ib290Onh4eCxvcmcuc3ByaW5nZnJhbWV3b3JrLnh4eDp5eXkgcGluayIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9
[Link to dependency relationship 1 source file]:https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZmxvd2NoYXJ0IFREIFxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PVxuYXp1cmUtc2RrLXNlcnZpY2UtbW9kdWxlW1wiYXp1cmUtc2RrLVtzZXJ2aWNlXS1bbW9kdWxlXVwiXVxuc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUtc2VydmljZS1tb2R1bGVbXCJzcHJpbmctY2xvdWQtc3RhcnRlci1henVyZS1bc2VydmljZV0tW21vZHVsZV1cIl1cblxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PVxuc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmUgLS0-IGF6dXJlLWNvcmVcbnNwcmluZy1jbG91ZC1henVyZS1jb3JlIC0tPiBhenVyZS1pZGVudGl0eVxuc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmUgLS0-IGF6dXJlLXJlc291cmNlbWFuYWdlclxuc3ByaW5nLWNsb3VkLWF6dXJlLWF1dG9jb25maWd1cmUgLS4tPiBvcmcuc3ByaW5nZnJhbWV3b3JrLmJvb3Q6eHh4XG5zcHJpbmctY2xvdWQtYXp1cmUtYXV0b2NvbmZpZ3VyZSAtLi0-IG9yZy5zcHJpbmdmcmFtZXdvcms6eHh4XG5zcHJpbmctY2xvdWQtYXp1cmUtYXV0b2NvbmZpZ3VyZSAtLT4gc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmVcbnNwcmluZy1jbG91ZC1henVyZS1hdXRvY29uZmlndXJlIC0uLT4gYXp1cmUtc2RrLXNlcnZpY2UtbW9kdWxlXG5zcHJpbmctY2xvdWQtc3RhcnRlci1henVyZSAtLT4gc3ByaW5nLWJvb3Qtc3RhcnRlclxuc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmUgLS0-IHNwcmluZy1jbG91ZC1henVyZS1hdXRvY29uZmlndXJlXG5zcHJpbmctY2xvdWQtc3RhcnRlci1henVyZS1zZXJ2aWNlLW1vZHVsZSAtLT4gc3ByaW5nLWNsb3VkLXN0YXJ0ZXItYXp1cmVcbnNwcmluZy1jbG91ZC1zdGFydGVyLWF6dXJlLXNlcnZpY2UtbW9kdWxlIC0tPiBhenVyZS1zZGstc2VydmljZS1tb2R1bGVcblxuJSU9PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT1cbmNsYXNzRGVmIGdyZWVuICBmaWxsOiM5ZjZcbmNsYXNzRGVmIHBpbmsgICBmaWxsOiNGRjY5QjRcbmNsYXNzRGVmIHllbGxvdyBmaWxsOiNmZjBcblxuY2xhc3MgYXp1cmUtc2RrLXNlcnZpY2UtbW9kdWxlLGF6dXJlLWNvcmUsYXp1cmUtaWRlbnRpdHksYXp1cmUtcmVzb3VyY2VtYW5hZ2VyIHllbGxvd1xuY2xhc3Mgc3ByaW5nLWNsb3VkLWF6dXJlLWNvcmUsc3ByaW5nLWNsb3VkLWF6dXJlLXNlcnZpY2UtbW9kdWxlLHNwcmluZy1jbG91ZC1henVyZS1hdXRvY29uZmlndXJlLHNwcmluZy1jbG91ZC1zdGFydGVyLWF6dXJlLHNwcmluZy1jbG91ZC1zdGFydGVyLWF6dXJlLXNlcnZpY2UtbW9kdWxlIGdyZWVuXG5jbGFzcyBvcmcuc3ByaW5nZnJhbWV3b3JrOnh4eCxzcHJpbmctYm9vdC1zdGFydGVyLG9yZy5zcHJpbmdmcmFtZXdvcmsuYm9vdDp4eHgsb3JnLnNwcmluZ2ZyYW1ld29yay54eHg6eXl5IHBpbmsiLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[spring-projects]: https://spring.io/projects
[transitive-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#transitive-dependencies
[optional-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html#optional-dependencies
[spring-boot-starter-data-redis]: https://github.com/spring-projects/spring-boot/blob/v2.5.3/spring-boot-project/spring-boot-starters/spring-boot-starter-data-redis/build.gradle