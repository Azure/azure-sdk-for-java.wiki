# Before you Start

[Java Azure SDK Design Guidelines](https://azure.github.io/azure-sdk/java_introduction.html) is the overall design guideline of the data-plane SDK.
Make sure you are familiar with concepts such as "Service Client" and "Packaging".

Make sure you are familiar with Git and Maven, especially the [Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

# Generate SDK

## Use SDK Automation from REST API specifications

:ballot_box_with_check:	It is recommended to configure TypeSpec package on [REST API specifications](https://github.com/Azure/azure-rest-api-specs). Please refer to [these guidelines](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/typespec-structure-guidelines.md).

Particularly, here is a sample for [tspconfig.yaml](https://github.com/Azure/azure-rest-api-specs/blob/main/specification/contosowidgetmanager/Contoso.Management/tspconfig.yaml).
Please make sure `service-dir`, `package-dir`, `namespace` (for typespec-java) is correctly configured.

- "parameters.service-dir.default" would be `sdk/<service>`
- "options.@azure-tools/typespec-java.package-dir" would be `<module>`

If you have your namespace reviewed and finalized as e.g. `azure-resourcemanager-elasticsearch (com.azure.resourcemanager.elasticsearch)`, `<service>` would be `elasticsearch`, `module` would be `azure-resourcemanager-elasticsearch`.

After configuration is completed, making a draft pull request on azure-rest-api-specs repository would automatically trigger SDK generation for all configured SDKs. The automation will create new pull request on azure-sdk-for-java repository. One can fork it for further development.

## Use TypeSpec defined in REST API specifications

:ballot_box_with_check: The package structure in the azure-rest-api-specs repository should follow [these guidelines](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/typespec-structure-guidelines.md#structure).

SDK will be generated under the SDK project folder of `azure-sdk-for-java`.

### Configuration

You can update `tsp-location.yaml` under SDK project folder to track the TypeSpec project.

Here is an example

You can refer to the [tsp-location.yaml](https://github.com/Azure/azure-sdk-tools/blob/main/doc/common/TypeSpec-Project-Scripts.md#tsp-locationyaml) which describes the supported properties in the file.

Here is an [example](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/standbypool/azure-resourcemanager-standbypool/tsp-location.yaml).

### Generate Code

With `tsp-location.yaml` ready, run the following [`tsp-client`](https://github.com/Azure/azure-sdk-tools/tree/main/tools/tsp-client) command from project directory (i.e. your current directory is `<sdk-repository-dir>/sdk/<service>/<module>`) to generate the code:

```ps
tsp-client update
```

:ballot_box_with_check: `tsp-client` can be installed globally via `npm install -g @azure-tools/typespec-client-generator-cli`.

# Build

See [Build](https://github.com/Azure/azure-sdk-for-java/wiki/TypeSpec-Java-QuickStart#build).