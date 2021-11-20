# Spring Cloud Azure 4.0 Reference

[TOC]

## Preface

Spring Cloud Azure offers a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

## [[ What is New in 4.0 since 3.10.x ]]

## Introduction

This first part of the reference documentation is a high-level overview of Spring Cloud Azure and the underlying concepts and some code snippets that can help you get up and running as quickly as possible.

This project consists of:
- [[ Spring Boot Support ]]
- [[ Spring Data Support ]]
- [[ Spring Security Support ]]
- [[ Spring Integration Support ]]
- [[ Spring Cloud Stream Support ]]

## [[ Getting Started ]]

## Reference

### [[ Configuration ]]

### [[ Authentication ]] (xiaolu)

### [[ Production Ready ]]

### [[ Auto Configure Azure SDK Clients ]] (@xiaolu)

### [[ Resource Handling ]]（@zhihao)

### [[ Secret Management ]] (@chenrujun)

### [[ Spring Data Support ]] (@zhihao)

### [[ Spring Security Support ]] (@chenrujun)

### [[ Spring Integration Support ]] (@yiliu)

### [[ Spring Cloud Stream Support ]] (@gary)

### Kafka Support (@moary)

Connect to Azure Event Hubs using Kafka libraries

### Redis Support (@moary)

### Resource Manager (@moary)

## Known Issues

1. scary Identity error log 

## Appendix 



### A. Configuration Properties

| Name                                                             | Required? | Default Value | Description                                                                                                              |
| ---------------------------------------------------------------- | --------- | ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| spring.cloud.azure.client.application-id                         |           |               | Represents current application and is used for telemetry/monitoring purposes.                                            |
| spring.cloud.azure.client.amqp.transport-type                    |           |               | Transport type for AMQP-based client.                                                                                                  |
| spring.cloud.azure.client.headers                                |           |               | Comma-delimited list of headers applied to each request sent with client.                                            |
| spring.cloud.azure.client.http.connect-timeout                   |           |               | Amount of time the request attempts to connect to the remote host and the connection is resolved.                                            |
| spring.cloud.azure.client.http.connection-idle-timeout           |           |               | Amount of time before an idle connection.                                                                                              |
| spring.cloud.azure.client.http.logging.allowed-header-names      |           |               | Comma-delimited list of whitelisted headers that should be logged.                                            |
| spring.cloud.azure.client.http.logging.allowed-query-param-names |           |               | Comma-delimited list of whitelisted query parameters.                                                                                  |
| spring.cloud.azure.client.http.logging.level                     |           |               | The level of detail to log on HTTP messages.                                                                                           |
| spring.cloud.azure.client.http.logging.prettyPrintBody           |           |               | Whether to pretty print the message bodies.                                                                                            |
| spring.cloud.azure.client.http.maximum-connection-pool-size      |           |               | Maximum connection pool size used by the underlying HTTP client.                                                                       |
| spring.cloud.azure.client.http.read-timeout                      |           |               | Amount of time used when reading the server response.                                                                                  |
| spring.cloud.azure.client.http.write-timeout                     |           |               | Amount of time each request being sent over the w                                                                                      |
| spring.cloud.azure.credential.client-certificate-password        |           |               | Password of the certificate file.                                                                                                      |
| spring.cloud.azure.credential.client-certificate-path            |           |               | Path of a PEM certificate file to use when performing service principal authentication with Azure.                                     |
| spring.cloud.azure.credential.client-id                          |           |               | Client id to use when performing service principal authentication with Azure.                                                          |
| spring.cloud.azure.credential.client-secret                      |           |               | Client secret to use when performing service principal authentication with Azure.                                                      |
| spring.cloud.azure.credential.managed-identity-client-id         |           |               | Client id to use when using managed identity to authenticate with Azure.                                                               |
| spring.cloud.azure.credential.username                           |           |               | Username to use when performing username/password authentication with Azure.                                                           |
| spring.cloud.azure.credential.password                           |           |               | Password to use when performing username/password authentication.                                                                      |
| spring.cloud.azure.profile.cloud                                 |           |               | Name of the Azure cloud to connect to.                                                                                                 |
| spring.cloud.azure.profile.environment.active-directory-endpoint |           |               |                                                                                                                                        |
| spring.cloud.azure.profile.subscription                          |           |               | Subscription id to use when connecting to Azure resources.                                                                             |
| spring.cloud.azure.profile.tenant-id                             |           |               | Tenant id for Azure resources.                                                                                                         |
| spring.cloud.azure.proxy.authentication-type                     |           |               | Authentication type used against the proxy.                                                                                            |
| spring.cloud.azure.proxy.hostname                                |           |               | The host of the proxy.                                                                                                                 |
| spring.cloud.azure.proxy.password                                |           |               | Password used to authenticate with the proxy.                                                                                          |
| spring.cloud.azure.proxy.port                                    |           |               | The port of the proxy.                                                                                                                 |
| spring.cloud.azure.proxy.type                                    |           |               | Type of the proxy.                                                                                                                     |
| spring.cloud.azure.proxy.username                                |           |               | Username used to authenticate with the proxy.                                                                                          |
| spring.cloud.azure.proxy.http.non-proxy-hosts                    |           |               | A list of hosts or CIDR to not use proxy HTTP/HTTPS connections through.                                                               |
| spring.cloud.azure.retry.backoff.delay                           |           |               | Amount of time to wait between retry attempts.                                                                                         |
| spring.cloud.azure.retry.backoff.max-delay                       |           |               | Maximum permissible amount of time between retry attempts.                                                                             |
| spring.cloud.azure.retry.backoff.multiplier                      |           |               | Multiplier used to calculate the next backoff delay. If positive, then used as a multiplier for generating the next delay for backoff. |
| spring.cloud.azure.retry.http.retry-after-header                 |           |               | HTTP header, such as Retry-After or x-ms-retry-after-ms, to lookup for the retry delay.                                                |
| spring.cloud.azure.retry.http.retry-after-time-unit              |           |               | Time unit to use when applying the retry delay.                                                                                        |
| spring.cloud.azure.retry.max-attempts                            |           |               | The maximum number of attempts.                                                                                                        |
| spring.cloud.azure.retry.timeout                                 |           |               | Amount of time to wait until a timeout.                                                                                                |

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
[Azure Portal]: https://ms.portal.azure.com/#home
[The OAuth 2.0 authorization code grant]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-auth-code-flow
[azure-spring-boot-sample-active-directory-webapp]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-webapp
[azure-spring-boot-sample-active-directory-resource-server]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-resource-server/README.md
[azure-spring-boot-sample-active-directory-resource-server-obo]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-resource-server-obo
[azure-spring-boot-sample-active-directory-resource-server-by-filter]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-resource-server-by-filter
[AAD App Roles feature]: https://docs.microsoft.com/azure/architecture/multitenant-identity/app-roles#roles-using-azure-ad-app-roles
[client credentials grant flow]: https://docs.microsoft.com/azure/active-directory/develop/v1-oauth2-client-creds-grant-flow
[configured in your manifest]: https://docs.microsoft.com/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps#examples
[docs]: https://docs.microsoft.com/azure/developer/java/spring-framework/configure-spring-boot-starter-java-app-with-azure-active-directory
[graph-api-list-member-of]: https://docs.microsoft.com/graph/api/user-list-memberof?view=graph-rest-1.0
[graph-api-list-transitive-member-of]: https://docs.microsoft.com/graph/api/user-list-transitivememberof?view=graph-rest-1.0
[instructions here]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/CONTRIBUTING.md
[spring logging document]: https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#boot-features-logging
[OAuth 2.0 implicit grant flow]: https://docs.microsoft.com/azure/active-directory/develop/v1-oauth2-implicit-grant-flow
[package]: https://mvnrepository.com/artifact/com.azure.spring/azure-spring-boot-starter-active-directory
[refdocs]: https://azure.github.io/azure-sdk-for-java/springboot.html#azure-spring-boot
[sample]: https://github.com/Azure-Samples/azure-spring-boot-samples
[set up in the manifest of your application registration]: https://docs.microsoft.com/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps
[Azure China]: https://docs.microsoft.com/azure/china/resources-developer-guide#check-endpoints-in-azure
[Incremental consent]: https://docs.microsoft.com/azure/active-directory/azuread-dev/azure-ad-endpoint-comparison#incremental-and-dynamic-consent
[register_an_application_in_portal]: https://docs.microsoft.com/azure/active-directory/develop/quickstart-register-app
[prerequisite]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/azure-spring-boot-starter-active-directory#prerequisites
[Accessing a web application]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/azure-spring-boot-starter-active-directory#accessing-a-web-application
[environment_checklist]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/ENVIRONMENT_CHECKLIST.md#ready-to-run-checklist
[Add azure-spring-boot-bom]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/AZURE_SPRING_BOMS_USAGE.md#add-azure-spring-boot-bom
[Conditional Access]: https://docs.microsoft.com/azure/active-directory/conditional-access
[Grant Access]: https://docs.microsoft.com/azure/active-directory/conditional-access/concept-conditional-access-grant
[Block Access]: https://docs.microsoft.com/azure/active-directory/conditional-access/howto-conditional-access-policy-block-access
[Resource server visiting other resource server]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/azure-spring-boot-starter-active-directory#resource-server-visiting-other-resource-servers
[multi-factor authentication]: https://docs.microsoft.com/azure/active-directory/authentication/concept-mfa-howitworks
[Require MFA for all users]: https://docs.microsoft.com/azure/active-directory/conditional-access/howto-conditional-access-policy-all-users-mfa
[configure webapiA]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-resource-server-obo#configure-your-middle-tier-web-api-a
[configure webapiB]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-resource-server/README.md#configure-web-api
[configure webapp]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-webapp/README.md#configure-access-other-resources-server
[ms-identity-java-spring-tutorial]:https://github.com/Azure-Samples/ms-identity-java-spring-tutorial
[authorization_code]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-auth-code-flow
[on_behalf_of]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow
[client_credentials]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow
[docs]: https://docs.microsoft.com/azure/developer/java/spring-framework/configure-spring-boot-starter-java-app-with-azure-active-directory-b2c-oidc
[refdocs]: https://azure.github.io/azure-sdk-for-java/springboot.html#azure-spring-boot
[package]: https://mvnrepository.com/artifact/com.azure.spring/azure-spring-boot-starter-active-directory-b2c
[sample]: https://github.com/Azure-Samples/azure-spring-boot-samples
[spring logging document]: https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#boot-features-logging
[environment_checklist]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/ENVIRONMENT_CHECKLIST.md#ready-to-run-checklist
[Add azure-spring-boot-bom]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/spring/AZURE_SPRING_BOMS_USAGE.md#add-azure-spring-boot-bom
[tutorial_create_tenant]: https://docs.microsoft.com/azure/active-directory-b2c/tutorial-create-tenant
[The OAuth 2.0 authorization code grant]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-auth-code-flow
[The OAuth 2.0 client credentials grant]: https://docs.microsoft.com/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow
[web_application_accessing_resource_servers]: https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring/azure-spring-boot-starter-active-directory-b2c#web-application-accessing-resource-servers
[azure-spring-boot-sample-active-directory-b2c-oidc]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-b2c-oidc
[azure-spring-boot-sample-active-directory-b2c-resource-server]: https://github.com/Azure-Samples/azure-spring-boot-samples/tree/tag_azure-spring-boot_3.6.0/aad/azure-spring-boot-sample-active-directory-b2c-resource-server
[ms-identity-java-spring-tutorial]:https://github.com/Azure-Samples/ms-identity-java-spring-tutorial


