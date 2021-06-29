
### Azure SDK supported authentication methods
|Azure SDK|[TokenCredential]|[AzureKeyCredential] / Key|[AzureSasCredential]|Connection String|*SharedKeyCredential|
|:-:|:-:|:-:|:-:|:-:|:-:|
|[Key Vault Secret][secret-client-builder]|✅|❌|❌|❌|❌|
|[Cosmos][cosmos-client-builder]|✅|✅|❌|❌|❌|
|[Storage Blob][blobservice-client-builder]|✅|❌|✅|✅|✅ [StorageSharedKeyCredential]|


[TokenCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/TokenCredential.java
[AzureKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/AzureKeyCredential.java
[AzureSasCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/core/azure-core/src/main/java/com/azure/core/credential/AzureSasCredential.java
[StorageSharedKeyCredential]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-common/src/main/java/com/azure/storage/common/StorageSharedKeyCredential.java
[secret-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/keyvault/azure-security-keyvault-secrets/src/main/java/com/azure/security/keyvault/secrets/SecretClientBuilder.java
[cosmos-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/cosmos/azure-cosmos/src/main/java/com/azure/cosmos/CosmosClientBuilder.java
[blobservice-client-builder]: https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/storage/azure-storage-blob/src/main/java/com/azure/storage/blob/BlobServiceClientBuilder.java