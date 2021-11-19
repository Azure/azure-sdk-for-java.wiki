# What's New in 4.0 since 3.10.x

This section covers the changes made from version 3.10 to version 4.0.0-beta.1.

## Unified Branding and Development Experience

1. Unified project name will make it easier for developers or users to get started with the libraries.
2. Artifact ids are unified and renamed according to related Spring projects, make it easier to locate the libraries you need.
3. Properties are unified to provide a consistent development experience.

## Single BOM Makes Dependency Management Easier

Merged two dependency BOMs into one made dependency management much easier.

## More Flexible and Secure Authentication

1. Managed Identity supported for first party Azure SDKs, which enables building credential-free applications.
2. Credential chain enabled by default, will find credentials from running environment, in the order of application properties, environment variables, managed identity, Intellij IDEA, Visual Studio Code, Azure CLI, and Azure PowerShell. It will provide better development experience.
3. All authentication methods supported for each SDK client, could configure different authentication methods for each sdk client in a flexible way.
4. Providing authentication not only in Azure service level, but also supports configuring at finer resource leve, such as configuring authentication for a Service Bus queue or Event Hubs event hub.

## All Azure SDK clients Can Be Auto-Configured in a Spring Boot Fashion

1. Synchronous and asynchronous clients are both auto-configured.
2. Users are not blocked to use Azure SDK features with raw clients.

## More Production Ready Features Added

1. Health indicator support will be automatically enabled for all Azure SDKs.
2. Spring Cloud Sleuth support is ready for all the HTTP-based Azure SDKs, all Azure SDKs' activities can be traced.

## Project Structure Refactored

1. Make the dependency structure between azure Spring modules clearer, each project has clear responsibility.
2. Enable users with different Spring abstractions such as Spring Data, Spring Integration to integrate Azure services easily.
3. Support all programming models supported by Spring which can be integrated with our Azure services.