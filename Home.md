**Important:** This wiki is for developers working on the Azure SDK for Java. If you want to learn more about how to use the Azure SDK for Java, there is [documentation available on docs.microsoft.com](https://docs.microsoft.com/azure/developer/java/sdk/overview).

Welcome to the Azure SDK for Java wiki! This wiki contains useful content and links for users of the Azure SDK for Java, as well as contributors to this SDK. There are two sections: for client libraries and for management libraries.

**Client** libraries follow the [Azure SDK Design Guidelines for Java](https://azure.github.io/azure-sdk/java/guidelines/) and share a number of core features such as HTTP retries, logging, transport protocols, authentication protocols, etc., so that once you learn how to use these features in one client library, you will know how to use them in other client libraries.

**Management** libraries enable you to provision specific resources. They are responsible for directly mirroring and consuming Azure service's REST endpoints.

## Client Library

* [[Frequently Asked Questions]]
* [[Azure Identity Examples]]
* [[Configuration]]
  * [[Configure HTTP Clients]]
* [[Performance Tuning]]
* [[Android Support]]
* [[Unit Testing]]
  * [[Parameterized test for SDK live test]]
* [[Test Proxy Migration]]
* [[Azure Json Migration]]
* [[New Checkstyle and Spotbugs pattern migration]]
* [[Writing Javadocs]]
* [[JavaDoc with CodeSnippet]]
* [[Serialization]]
* [[Protocol Methods]]
  * [[Protocol Methods - Evolving]]
  * [[Protocol Methods - Quickstart with AutoRest | Protocol Methods Quickstart with AutoRest]]
* [[TypeSpec-Java Quickstart]]

#### Extension Points

* [[Custom HTTP clients]]
* [[Custom JSON serializer]]

### Contributor Guides

This section contains guidance for people *building* the Azure Java SDK:

* [[Getting Started Guidance]]
* [[Adding a Module]]
* [[Building|Building]]
* [[Writing Performance Tests]]
* [[Working with AutoRest]]
* [[Deprecation|Deprecation]]
* [[BOM guidelines]]
* [[Release process]]
* [[Access helpers]]

## Management Library

* [[ Authentication | [Management]-Authentication ]]
* [[ Client configuration | [Management]-Configuration ]]
* [[ Synchronous calls | [Management]-Synchronous-calls ]]
* [[ Asynchronous calls | [Management]-Asynchronous-calls ]]

For more documentation on how to use the Azure Management Libraries for Java, please see [Azure Management Libraries for Java](https://aka.ms/azsdk/java/mgmt).