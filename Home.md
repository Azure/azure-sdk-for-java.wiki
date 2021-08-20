Welcome to the Azure SDK for Java wiki! This wiki contains useful content and links for users of the Azure SDK for Java, as well as contributors to this SDK. There are two sections: for client libraries and for management libraries.

**Client** libraries follow the [Azure SDK Design Guidelines for Java](https://azure.github.io/azure-sdk/java/guidelines/) and share a number of core features such as HTTP retries, logging, transport protocols, authentication protocols, etc., so that once you learn how to use these features in one client library, you will know how to use them in other client libraries.

**Management** libraries enable you to provision specific resources. They are responsible for directly mirroring and consuming Azure service's REST endpoints.

## Client Library

### User Guides

This section contains guidance for people *using* the Azure Java SDK:

* [[Frequently Asked Questions]]
* [[Migration Guides]]
* [[Creating Service Clients]]
* [[Logging|Logging-with-Azure-SDK]]
* [[Exceptions]]
* [[Identity and Authentication]]
* [[Configuration]]
* [[Tracing]]
* [[HTTP clients]]
* [[HTTP pipelines]]
* [[Proxying]]
* [[Pagination and Iteration]]
* [Long-running operations](https://github.com/Azure/azure-sdk-for-java/wiki/Supporting-long-running-operations-in-a-client-library)
* [[Performance Tuning]]
* [[Android Support]]
* [[Unit Testing]]
* [[JavaDoc with CodeSnippet]]
* [[Serialization]]

#### Extension Points

* [[Custom HTTP clients]]
* [[Custom HTTP pipeline policies]]
* [[Custom JSON serializer]]
* [[Tracing plugins]]
* [[PartitionManagers for Event Processor]]

#### Troubleshooting

* [[Diagnosing Networking Issues]]
 
### Contributor Guides

This section contains guidance for people *building* the Azure Java SDK:

* [[Getting Started Guidance]]
* [[Adding a Module]]
* [[Building|Building]]
* [[Writing Performance Tests]]
* [[Working with AutoRest]]
* [[Deprecation|Deprecation]]
* [[Supporting long running operations in a client library]]
* [[Performance benchmarks]]
* [[BOM guidelines]]
* [[Release process]]

## Management Library

This section contains guidance for people *managing* services through the Azure Management Libraries for Java:

### User Guides

* [[ Authentication | [Management]-Authentication ]]
* [[ Client configuration | [Management]-Configuration ]]
* [[ Synchronous calls | [Management]-Synchronous-calls ]]
* [[ Asynchronous calls | [Management]-Asynchronous-calls ]]

For more documentation on how to use the Azure Management Libraries for Java, please see [Azure Management Libraries for Java](https://aka.ms/azsdk/java/mgmt).