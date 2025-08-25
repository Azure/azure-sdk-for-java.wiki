<!-- TOC depthfrom:1 depthto:2 orderedlist:false updateonsave:false withlinks:true -->

- [Before you Start](#before-you-start)
- [Verify that TypeSpec Source is Correct](#verify-that-typespec-source-is-correct)
- [Generate SDK](#generate-sdk)
    - [Use SDK Generation Pipeline](#use-sdk-generation-pipeline)
    - [Code Generation in Local](#code-generation-in-local)
- [Build](#build)
- [Create Pull Request](#create-pull-request)
- [Package Release](#package-release)
- [Appendix](#appendix)
    - [Generate code without the script](#generate-code-without-the-script)

<!-- /TOC -->

# Before you Start

[Java Azure SDK Design Guidelines](https://azure.github.io/azure-sdk/java_introduction.html) is the overall design guideline of the client SDK.
Make sure you are familiar with concepts such as "Service Client" and "Packaging".

Make sure you are familiar with Git and Maven, especially the [Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

See [Prerequisite](https://www.npmjs.com/package/@azure-tools/typespec-java) of `@azure-tools/typespec-java`. Make sure that NodeJS, JDK, Maven is installed.

# Verify that TypeSpec Source is Correct

:ballot_box_with_check: The package structure in the azure-rest-api-specs repository should follow [these guidelines](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/typespec-structure-guidelines.md#structure).

Here is a sample for [tspconfig.yaml](https://github.com/Azure/azure-rest-api-specs/blob/main/specification/contosowidgetmanager/Contoso.Management/tspconfig.yaml).
Please make sure `service-dir`, `package-dir`, `namespace` (for typespec-java) is correctly configured.

- "parameters.service-dir.default" would be `sdk/<service>`
- "options.@azure-tools/typespec-java.package-dir" would be `<module>`

If you have your namespace reviewed and finalized as e.g. `azure-resourcemanager-elasticsearch (com.azure.resourcemanager.elasticsearch)`, `<service>` would be `elasticsearch`, `module` would be `azure-resourcemanager-elasticsearch`.

SDK module would be generated under the SDK project folder at `sdk/<service>/<module>`.

# Generate SDK

## Use SDK Generation Pipeline

:ballot_box_with_check:	It is recommended to configure TypeSpec package on [REST API specifications](https://github.com/Azure/azure-rest-api-specs). Please refer to [these guidelines](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/typespec-structure-guidelines.md).

After configuration is completed, run the [SDK Generation Pipeline](https://dev.azure.com/azure-sdk/internal/_build?definitionId=7421) to generate the SDK.

You need to configure the path to the `tspconfig.yaml`, and the `api-version` of the service.
If the Pull Request of the service have not been merged, you can use the branch/tag or the commit ID to run the pipeline.

![Screenshot 2025-05-15 161507](https://github.com/user-attachments/assets/23cd847d-90bc-43b8-bde2-a0bacfcd63e3)

Here is an [example PR](https://github.com/Azure/azure-sdk-for-java/pull/46348) that is created by the SDK Generation Pipeline.

## Code Generation in Local

### Prerequisite

Install [Git](https://git-scm.com/downloads). (Verify by running `git --version`)

Install [Node.js](https://nodejs.org/) 20 or above. (Verify by running `node --version`)

Install [Java](https://docs.microsoft.com/java/openjdk/download) 11 or above. (Verify by running `java --version`)

Install [Maven](https://maven.apache.org/install.html). (Verify by running `mvn --version`)

Install [Python](https://www.python.org/downloads/). (Verify by running `python --version`)

Install Python lib.
```ps
pip install --upgrade wheel PyYAML requests
```

Install tsp-client.
```ps
npm install -g "@azure-tools/typespec-client-generator-cli"
```

### Local clone the repositories

Make sure that you have [forked `Azure/azure-rest-api-specs`](https://github.com/Azure/azure-rest-api-specs/fork) and [`Azure/azure-sdk-for-java`](https://github.com/Azure/azure-sdk-for-java/fork).

Clone the fork to your local
```ps
git clone "https://github.com/{YOUR_GITHUB_USERNAME}/azure-rest-api-specs.git"
git clone "https://github.com/{YOUR_GITHUB_USERNAME}/azure-sdk-for-java.git"
```

If you already have the repositories on your local, make sure you are on `main` branch, and the code is latest.
```ps
git checkout main
git pull
```

### Generate

Create a local json file named `generatedInput.json` with content similar to that shown below.
```json
{
  "dryRun": false,
  "specFolder": "LOCAL_AZURE-REST-API-SPECS_REPO_ROOT",
  "headSha": "SHA_OF_AZURE-REST-API-SPECS_REPO",
  "repoHttpsUrl": "https://github.com/Azure/azure-rest-api-specs",
  "relatedTypeSpecProjectFolder": [
    "specification/SERVICE_DIRECTORY_NAME/PACKAGE_DIRECTORY_NAME/"
  ]
}
```

Run the generate script at the root folder of your cloned `azure-sdk-for-java`.
```ps
python eng/automation/generate.py "PATH_TO_generatedInput.json" "generatedOutput.json"
```

Review the generated files.

# [Build](https://github.com/Azure/azure-sdk-for-java/wiki/TypeSpec-Java-QuickStart#build)

# [Create Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

# [Package Release](https://github.com/Azure/azure-sdk-for-java/wiki/TypeSpec-Java-QuickStart#package-release)

# Appendix

## Generate code without the script

For initial set up, from the root of the SDK repo, run script
```ps
tsp-client init -c "URL_TO_TSPCONFIG_YAML"
```

For updating TypeSpec generated SDK, run script below in the SDK module folder (`sdk/<service>/<module>`) where `tsp-location.yaml` exists
```ps
tsp-client update
```
