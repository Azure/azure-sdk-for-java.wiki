# Overview

## Problem statement

There are many friction points when it comes to developer experience for Spring on Azure. Starting from the discovery phase to find documentation, getting started, progress to day30 and finally going to production.

1. I cannot find documentation.
2. Documentation and samples does not exist. For example, there is no samples for using content type attribute in azure storage
3. Documentation is not easy to follow and irrelevant to the problem I'm trying to solve.
4. Doc and sample is not current.

These are a few examples that Spring developers may face related to documentation content. Over the years the collective team has actually created documentation and samples that covers many common asks. However, information is strewn in MS docs, MS learn, many buried in various GitHub repos. Furthermore, assets can be outdated or without proper documentation to guide the reader through.



# Scope

Provide one-stop-shop for Spring developers to discover, learn and developer Spring Apps on Azure.

## In-scope

1. Curated blogs, documentation and samples, catalogued by spring projects and Azure services

    - Spring projects: All Spring projects that can be used together with Azure services.
      + Spring Framework
      + Spring Boot
      + Spring Cloud
      + Spring Data
      + Spring Integration
      + Spring Security
    - Azure services: All Azure services that can be used with Spring.
      + Azure Spring Apps
      + App service
      + AKS
      + Azure Database for MySQL
      + PostgreSQL
      + Cosmos
      + Azure Active Directory
      + Event Hubs
      + Service Bus
      + App Configuration
      + Key Vault
      + Storage
      + Redis Cache.
    - Catalog and maintain all Azure Spring Apps and Spring Cloud Azure samples. Set guidelines for Spring on Azure samples.

O2. Ongoing maintenance of curated documentation and samples.


## Out-of-scope

# User stories

As a Spring Developer…

1. I can find documentation on using Spring and Azure from
   - Search engine
   - MS documentation
   - Partner documentation
   - VS code and Intellij IDEA plugins
   - Github
   - Spring on Azure documentation portal on MS Docs

2. I can find quickstarts that helps me to get started with my Spring development on Azure services.

3. I can find developer guides that helps build my real-world apps with Azure services.

4. I can find a learning path for me to progress my skills (in the context of Spring on Azure development)

5. I can find best practices on (in the context of Spring development)
   - Security
   - Messaging
   - Data
   - HA/DR

6. I can find reference architecture on (in the context of Spring development)
   - Security
   - Messaging
   - Data
   - HA/DR

7. I can expect to see consistent style in Spring on Azure documentation and sample

8. I can find Spring sample apps to run in
   - App service
   - Azure Spring Apps (both Standard and Enterprise tier)
   - AKS and Container Apps

9. I can find documentation and samples explaining how to establish credential-free connection with:
   - MySQL
   - PostgreSQL
   - SQL DB
   - Cosmos
   - Event Hubs
   - Service Bus
   - Redis
   - Blob storage

10. I can learn where can I run distributed Spring application using Dapr, Service Mesh and Spring Cloud.

11. I can learn options for running different types of Spring apps on Azure
    - Asynchronous apps
    - Web apps
    - Event driven apps
    - Batch processing data

12. I can learn how to config and run my Spring apps in Azure Spring Apps, App service and AKS

13. I can learn how to instrument telemetry in my Spring apps using Micrometer and OpenTelemetry

14. I can learn how to troubleshoot my Spring apps in Azure Spring Apps, App service and AKS

15. I can learn how to modernize my apps using Spring

16. I can find updated content. For example: After new spring versions are released, the guides and samples will be updated.

17. I can read and subscribe to curated content about Spring and Azure services. Content includes: new features, CVE, general customer communication and updates


As an Operator (some may apply to Spring Developer too)…

1. I can find possible destinations to run my Spring apps along with recommendations.

2. I can learn how to migrate my Spring apps in Azure Spring Apps, App service and AKS

3. I can learn how to deploy my Spring apps in Azure Spring Apps, App service and AKS

4. I can learn how to monitor my Spring apps in Azure Spring Apps, App service and AKS using Azure Monitor, and at least one 3rd party APM
   - Logs
   - Metrics
   - trace

5. I can learn how to scale my Spring apps in Azure Spring Apps, App service and AKS using for performance, HA or save cost
   - Default metrics available in Azure monitor
   - KEDA

6. I can find techniques to optimize:
   - JVM
   - Tomcat
   - Netty


# Success Metrics

Page views

Github metrics: comments, stars, fork

Time spent 