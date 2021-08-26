## Authenticate/Authorize Methods
### Authenticate with Azure Active Directory
This method leverages the Azure Active Directory as the Authorization Server and performs an OAuth 2.0 request to acquire an access token. The access token could be issued to: 
- Users
- Service principals
- Managed identities for Azure resources

#### Authorize with access tokens in HTTP requests
Pass the access token in the Authorization header using the Bearer scheme:
```
Request:
GET /container/file.txt
Authorization: Bearer eyJ0eXAiO...V09ccgQ
Host: sampleoautheast2.blob.core.windows.net
```
#### Authorize with access tokens in AMQP
The [AMQP Claims-Based-Authorization (CBS)](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide#claims-based-authorization) specification draft builds on the management specification request/response pattern, and describes a generalized model for how to use federated security tokens with AMQP. CBS defines a virtual management node, named $cbs, to be provided by the messaging infrastructure. The management node accepts tokens on behalf of any other nodes in the messaging infrastructure. The token type could be either `jwt` or `servicebus.windows.net:sastoken`. 

### Authorize with Shared Access Signature
#### Storage
A shared access signature (SAS) is a URI that grants restricted access rights to Azure Storage resources.
![SAS URI](https://docs.microsoft.com/en-us/azure/storage/common/media/storage-sas-overview/sas-storage-uri.png)

 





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
