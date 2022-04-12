
# Feature Spec

## Background
1. [Spring](https://spring.io/why-spring) is the world's most popular Java framework. 
2. [Azure](https://azure.microsoft.com/en-us/overview/what-is-azure/) is a cloud platform that provides more than 200 produces and cloud services designed to help user bring new solutions to life.

## Current Problem
When a customer use Spring and Azure, here is the flow chart to get document:

![image](https://user-images.githubusercontent.com/13167207/162892612-fd458ed3-b6f2-4b9b-aec1-e4b47beef968.png)

[Click here to edit this image](https://mermaid-js.github.io/mermaid-live-editor/edit/#pako:eNp9k8lOwzAQhl9l5AuXgsR2yQEETTcKBVE4oKQHE08bi8QOXqgg7bvjJM0CVOQUWTPffP5t5ySSDIlHVopmMTz5oQD3XQU-fmAiM1QLODy8gM0E1lQYMBKsRtCZ4mIFVDC4-rIKIUqkZUewget8KuQa1jG6VVe9QgMKE2qQAZPR5bYacF1RX1BvoB_MkaooLnEKKQMTuxHlWtWljxY_2mZyA37woORrgikce9DYumpxYOBtj8O75arC1bR-SRvko_2Og47jMHisxTqAQaszanROujoRLXSWvNxZM6HuH5b94yYyh1f1DOAaaJYlPKIOWzuNO06TvU7j1ummcTrtOglpQBeH9u_EIrjYrWiMBFVc1vxJyZ_mz4Kh0qY4s05m047f7V6_aet31_id_c3MtvxfhNuSMMv9SrlIVZvd5cmUZPZHYrOO0X3w7C7vL9ysFXpohM6dUIWX1rDy3GSVXD2Du7oCQXokRZVSztwrygtkSNyEFEPiuV-GS2oTE5JQbF2pzQrYgHEjFfGWNNHYI9QaOf8UEfGMslgX-Zy6R5nuqrbf6PoyPw)

## Features User Wanted

### I Can Find Docs (Samples) Easily

1. I can find best practices on using Spring and Azure. For example:

    1.1. Is there any official web page that I can find search for doc and samples

    1.2. Is there any IDE plugin or other tools that is officially suggested when testing and deploying Spring application in Azure?

2. I can find docs by Spring projects. For example, I want some doc about using Spring Cloud Stream.

3. I can find docs by Azure resources. For example, I want some doc about using Azure Active Directory.

4. I learn starting from the basics and build my knowledge on top of things I've learned. For example:

    4.1. I know nothing about spring-security and Azure Active Directory. I want to find a doc that teaches me implement single sign-on in my application.

    4.2. I already implemented single sign-on in my application, how can I implement access control by Azure Active Directory.

5. I can find updated content. For example: After sprig-boot released a new version, the guides and samples will be updated.

### I Can Read and Subscribe News About Spring and Azure from Blogs

1. I want to be notified if there is any new features of Spring projects that can be used with Azure resources.

2. I want to be notified if there is any new features of Spring Cloud Azure libraries.

3. I want to be notified if there is any new features of Azure resources that can be used in Spring application.

# Spike Research

## Current Situation about Docs and Samples

**Spring and Azure** related documents:

1. [spring.io](https://spring.io/)
2. [MS docs about Java for Azure](https://docs.microsoft.com/en-us/azure/developer/java/)
3. [MS docs about Spring Cloud Azure](https://docs.microsoft.com/en-us/azure/developer/java/spring-framework/).
4. [Spring Cloud Azure Reference Documentation](https://microsoft.github.io/spring-cloud-azure/current/reference/html/index.html).
5. [MS docs about Azure Spring Cloud](https://docs.microsoft.com/en-us/azure/spring-cloud/).

**Spring and Azure** related samples:
1. [azure-spring-boot-samples GitHub repository](https://github.com/Azure-Samples/azure-spring-boot-samples).
2. [All GitHub repositories about Spring](https://github.com/orgs/Azure-Samples/repositories?q=spring&type=all&language=&sort=)

