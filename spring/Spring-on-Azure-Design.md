
# Feature Spec

## Background
1. [Spring](https://spring.io/why-spring) is the world's most popular Java framework. 
2. [Azure](https://azure.microsoft.com/en-us/overview/what-is-azure/) is a cloud platform that provides more than 200 produces and cloud services designed to help developers bring new solutions to life.

## Current Problem
When a customer use Spring and Azure, here is the flow chart to get document:

```mermaid
graph TD
    A[Developer] --> |I want to develop a spring application which use Azure cloud. | B{Know where to get related doc?}
    B --> |Yes| C[Search and read the searched docs.]
    B --> |No| D[Problem 1: Developer don't know where to get required doc.]
    C --> E{Get related doc?}
    E --> |Yes| F[Read the doc.]
    E --> |No| G[Problem 2: Developer can't find related doc.]
    F --> H{Know whether the doc is applicable?}
    H --> |Yes| I[Read the doc.]
    H --> |No| J[Problem 3: Developer not sure whether the doc is applicable to his secnario.]
    I --> K{Understand doc?}
    K --> |Yes| L[Read the doc.]
    K --> |No| M[Problem 4: Developer can't understand the doc.]
    L --> N{Doc is latest and reproducable?}
    N --> |Yes| O[Use the doc.]
    N --> |No| P[Problem 5: Doc is outdated or no-reproducable.]
```


1. Developers don't know where to find the required document.
2. After got the documents by searching, developers are not sure whether the document is applicable to their scenario.
3. Lack document for advanced scenarios.

## Goal
1. Help developers know where to find **Spring and Azure** related documents.
2. Help developers know whether this document is applicable to their scenario easily.
3. Provide more documents about advanced scenarios.

# Spike Research

**Spring and Azure** related documents:

1. [spring.io](https://spring.io/)
2. [MS docs about Java for Azure](https://docs.microsoft.com/en-us/azure/developer/java/)
3. [MS docs about Spring Cloud Azure](https://docs.microsoft.com/en-us/azure/developer/java/spring-framework/).
4. [Spring Cloud Azure Reference Documentation](https://microsoft.github.io/spring-cloud-azure/current/reference/html/index.html).
5. [MS docs about Azure Spring Cloud](https://docs.microsoft.com/en-us/azure/spring-cloud/).

**Spring and Azure** related samples:
1. [azure-spring-boot-samples GitHub repository](https://github.com/Azure-Samples/azure-spring-boot-samples).
2. [All GitHub repositories about Spring](https://github.com/orgs/Azure-Samples/repositories?q=spring&type=all&language=&sort=)

