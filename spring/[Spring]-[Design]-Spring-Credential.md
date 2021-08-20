
### Azure SDK supported authentication methods
|Azure SDK|[TokenCredential]|[AzureKeyCredential] / Key|[AzureNamedKeyCredential]|[AzureSasCredential]|Connection String|*SharedKeyCredential|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|[Key Vault Secret][secret-client-builder]|✅|❌|❌|❌|❌|❌|
|[Cosmos][cosmos-client-builder]|✅|✅|❌|❌|❌|❌|
|[Storage Blob][blobservice-client-builder]|✅|❌|❌|✅|✅|✅ [StorageSharedKeyCredential]|
|[Storage File Share][shareservice-client-builder]|❌|❌|❌|✅|✅|✅ [StorageSharedKeyCredential]|
|[Storage Queue][queue-client-builder]|✅|❌|❌|✅|✅|✅ [StorageSharedKeyCredential]|
|[Event Hubs][eventhubs-client-builder]|✅|❌|✅|✅|✅|✔️ [EventHubSharedKeyCredential] (not exposed on its builder)|
|[Service Bus][shareservice-client-builder]|✅|❌|✅|✅|✅|✔️ [ServiceBusSharedKeyCredential] (not exposed on its builder)|



[TokenCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/TokenCredential.java
[AzureKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/AzureKeyCredential.java
[AzureNamedKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/AzureNamedKeyCredential.java
[AzureSasCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/AzureSasCredential.java
[StorageSharedKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-common/src/main/java/com/azure/storage/common/StorageSharedKeyCredential.java
[EventHubSharedKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/eventhubs/azure-messaging-eventhubs/src/main/java/com/azure/messaging/eventhubs/implementation/EventHubSharedKeyCredential.java
[ServiceBusSharedKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/src/main/java/com/azure/messaging/servicebus/implementation/ServiceBusSharedKeyCredential.java
[secret-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/keyvault/azure-security-keyvault-secrets/src/main/java/com/azure/security/keyvault/secrets/SecretClientBuilder.java
[cosmos-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/cosmos/azure-cosmos/src/main/java/com/azure/cosmos/CosmosClientBuilder.java
[blobservice-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-blob/src/main/java/com/azure/storage/blob/BlobServiceClientBuilder.java
[shareservice-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-file-share/src/main/java/com/azure/storage/file/share/ShareServiceClientBuilder.java
[queue-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-queue/src/main/java/com/azure/storage/queue/QueueClientBuilder.java
[eventhubs-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/eventhubs/azure-messaging-eventhubs/src/main/java/com/azure/messaging/eventhubs/EventHubClientBuilder.java
[servicebus-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/src/main/java/com/azure/messaging/servicebus/ServiceBusClientBuilder.java
