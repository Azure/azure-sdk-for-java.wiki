# Goal
To support all Azure Identity supported credential types and configuration options for Event Hubs Kafka when using Spring Cloud Azure support.

# Configuration Properties

1. Common configuration
```properties
spring.kafka.properties.azure.credential.client-certificate-password
spring.kafka.properties.azure.credential.client-certificate-path
spring.kafka.properties.azure.credential.client-id
spring.kafka.properties.azure.credential.client-secret
spring.kafka.properties.azure.credential.managed-identity-enabled
spring.kafka.properties.azure.credential.password
spring.kafka.properties.azure.credential.username
spring.kafka.properties.azure.profile.cloud-type
spring.kafka.properties.azure.profile.environment.active-directory-endpoint
spring.kafka.properties.azure.profile.environment.active-directory-graph-api-version
spring.kafka.properties.azure.profile.environment.active-directory-graph-endpoint
spring.kafka.properties.azure.profile.environment.active-directory-resource-id
spring.kafka.properties.azure.profile.environment.azure-application-insights-endpoint
spring.kafka.properties.azure.profile.environment.azure-data-lake-analytics-catalog-and-job-endpoint-suffix
spring.kafka.properties.azure.profile.environment.azure-data-lake-store-file-system-endpoint-suffix
spring.kafka.properties.azure.profile.environment.azure-log-analytics-endpoint
spring.kafka.properties.azure.profile.environment.data-lake-endpoint-resource-id
spring.kafka.properties.azure.profile.environment.gallery-endpoint
spring.kafka.properties.azure.profile.environment.key-vault-dns-suffix
spring.kafka.properties.azure.profile.environment.management-endpoint
spring.kafka.properties.azure.profile.environment.microsoft-graph-endpoint
spring.kafka.properties.azure.profile.environment.portal
spring.kafka.properties.azure.profile.environment.publishing-profile
spring.kafka.properties.azure.profile.environment.resource-manager-endpoint
spring.kafka.properties.azure.profile.environment.sql-management-endpoint
spring.kafka.properties.azure.profile.environment.sql-server-hostname-suffix
spring.kafka.properties.azure.profile.environment.storage-endpoint-suffix
spring.kafka.properties.azure.profile.subscription-id
spring.kafka.properties.azure.profile.tenant-id
```

2. Consumer configuration

```properties
spring.kafka.consumer.properties.azure.credential.client-certificate-password
spring.kafka.consumer.properties.azure.credential.client-certificate-path
spring.kafka.consumer.properties.azure.credential.client-id
spring.kafka.consumer.properties.azure.credential.client-secret
spring.kafka.consumer.properties.azure.credential.managed-identity-enabled
spring.kafka.consumer.properties.azure.credential.password
spring.kafka.consumer.properties.azure.credential.username
spring.kafka.consumer.properties.azure.profile.cloud-type
spring.kafka.consumer.properties.azure.profile.environment.active-directory-endpoint
spring.kafka.consumer.properties.azure.profile.environment.active-directory-graph-api-version
spring.kafka.consumer.properties.azure.profile.environment.active-directory-graph-endpoint
spring.kafka.consumer.properties.azure.profile.environment.active-directory-resource-id
spring.kafka.consumer.properties.azure.profile.environment.azure-application-insights-endpoint
spring.kafka.consumer.properties.azure.profile.environment.azure-data-lake-analytics-catalog-and-job-endpoint-suffix
spring.kafka.consumer.properties.azure.profile.environment.azure-data-lake-store-file-system-endpoint-suffix
spring.kafka.consumer.properties.azure.profile.environment.azure-log-analytics-endpoint
spring.kafka.consumer.properties.azure.profile.environment.data-lake-endpoint-resource-id
spring.kafka.consumer.properties.azure.profile.environment.gallery-endpoint
spring.kafka.consumer.properties.azure.profile.environment.key-vault-dns-suffix
spring.kafka.consumer.properties.azure.profile.environment.management-endpoint
spring.kafka.consumer.properties.azure.profile.environment.microsoft-graph-endpoint
spring.kafka.consumer.properties.azure.profile.environment.portal
spring.kafka.consumer.properties.azure.profile.environment.publishing-profile
spring.kafka.consumer.properties.azure.profile.environment.resource-manager-endpoint
spring.kafka.consumer.properties.azure.profile.environment.sql-management-endpoint
spring.kafka.consumer.properties.azure.profile.environment.sql-server-hostname-suffix
spring.kafka.consumer.properties.azure.profile.environment.storage-endpoint-suffix
spring.kafka.consumer.properties.azure.profile.subscription-id
spring.kafka.consumer.properties.azure.profile.tenant-id
```

3. Producer configuration
```properties
spring.kafka.producer.properties.azure.credential.client-certificate-password
spring.kafka.producer.properties.azure.credential.client-certificate-path
spring.kafka.producer.properties.azure.credential.client-id
spring.kafka.producer.properties.azure.credential.client-secret
spring.kafka.producer.properties.azure.credential.managed-identity-enabled
spring.kafka.producer.properties.azure.credential.password
spring.kafka.producer.properties.azure.credential.username
spring.kafka.producer.properties.azure.profile.cloud-type
spring.kafka.producer.properties.azure.profile.environment.active-directory-endpoint
spring.kafka.producer.properties.azure.profile.environment.active-directory-graph-api-version
spring.kafka.producer.properties.azure.profile.environment.active-directory-graph-endpoint
spring.kafka.producer.properties.azure.profile.environment.active-directory-resource-id
spring.kafka.producer.properties.azure.profile.environment.azure-application-insights-endpoint
spring.kafka.producer.properties.azure.profile.environment.azure-data-lake-analytics-catalog-and-job-endpoint-suffix
spring.kafka.producer.properties.azure.profile.environment.azure-data-lake-store-file-system-endpoint-suffix
spring.kafka.producer.properties.azure.profile.environment.azure-log-analytics-endpoint
spring.kafka.producer.properties.azure.profile.environment.data-lake-endpoint-resource-id
spring.kafka.producer.properties.azure.profile.environment.gallery-endpoint
spring.kafka.producer.properties.azure.profile.environment.key-vault-dns-suffix
spring.kafka.producer.properties.azure.profile.environment.management-endpoint
spring.kafka.producer.properties.azure.profile.environment.microsoft-graph-endpoint
spring.kafka.producer.properties.azure.profile.environment.portal
spring.kafka.producer.properties.azure.profile.environment.publishing-profile
spring.kafka.producer.properties.azure.profile.environment.resource-manager-endpoint
spring.kafka.producer.properties.azure.profile.environment.sql-management-endpoint
spring.kafka.producer.properties.azure.profile.environment.sql-server-hostname-suffix
spring.kafka.producer.properties.azure.profile.environment.storage-endpoint-suffix
spring.kafka.producer.properties.azure.profile.subscription-id
spring.kafka.producer.properties.azure.profile.tenant-id
```

4. Admin configuration
```properties
spring.kafka.azure.admin.properties.credential.client-certificate-password
spring.kafka.azure.admin.properties.credential.client-certificate-path
spring.kafka.azure.admin.properties.credential.client-id
spring.kafka.azure.admin.properties.credential.client-secret
spring.kafka.azure.admin.properties.credential.managed-identity-enabled
spring.kafka.azure.admin.properties.credential.password
spring.kafka.azure.admin.properties.credential.username
spring.kafka.azure.admin.properties.profile.cloud-type
spring.kafka.azure.admin.properties.profile.environment.active-directory-endpoint
spring.kafka.azure.admin.properties.profile.environment.active-directory-graph-api-version
spring.kafka.azure.admin.properties.profile.environment.active-directory-graph-endpoint
spring.kafka.azure.admin.properties.profile.environment.active-directory-resource-id
spring.kafka.azure.admin.properties.profile.environment.azure-application-insights-endpoint
spring.kafka.azure.admin.properties.profile.environment.azure-data-lake-analytics-catalog-and-job-endpoint-suffix
spring.kafka.azure.admin.properties.profile.environment.azure-data-lake-store-file-system-endpoint-suffix
spring.kafka.azure.admin.properties.profile.environment.azure-log-analytics-endpoint
spring.kafka.azure.admin.properties.profile.environment.data-lake-endpoint-resource-id
spring.kafka.azure.admin.properties.profile.environment.gallery-endpoint
spring.kafka.azure.admin.properties.profile.environment.key-vault-dns-suffix
spring.kafka.azure.admin.properties.profile.environment.management-endpoint
spring.kafka.azure.admin.properties.profile.environment.microsoft-graph-endpoint
spring.kafka.azure.admin.properties.profile.environment.portal
spring.kafka.azure.admin.properties.profile.environment.publishing-profile
spring.kafka.azure.admin.properties.profile.environment.resource-manager-endpoint
spring.kafka.azure.admin.properties.profile.environment.sql-management-endpoint
spring.kafka.azure.admin.properties.profile.environment.sql-server-hostname-suffix
spring.kafka.azure.admin.properties.profile.environment.storage-endpoint-suffix
spring.kafka.azure.admin.properties.profile.subscription-id
spring.kafka.azure.admin.properties.profile.tenant-id
```