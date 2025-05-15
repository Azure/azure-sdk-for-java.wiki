<!-- TOC depthfrom:1 depthto:2 orderedlist:false updateonsave:false withlinks:true -->

- [Before you Start](#before-you-start)
- [Generate SDK](#generate-sdk)
    - [Module folder in SDK repository](#module-folder-in-sdk-repository)
    - [Use SDK Generation Pipeline](#use-sdk-generation-pipeline)
    - [First-time Code Generation in Local](#first-time-code-generation-in-local)
    - [Follow-up Code Generation in Local](#follow-up-code-generation-in-local)
- [Build](#build)
- [Install for Local Test](#install-for-local-test)
- [Improve SDK Documentation](#improve-sdk-documentation)
- [Feature Checklist](#feature-checklist)
- [Review API Documentation](#review-api-documentation)
- [Improve SDK Code](#improve-sdk-code)
- [Code Review](#code-review)
- [Package Release](#package-release)
    - [Prepare Release Script](#prepare-release-script)
    - [Merge Increment Versions PR](#merge-increment-versions-pr)
- [Appendix](#appendix)
    - [Java Development Environment](#java-development-environment)
    - [Adding Tests](#adding-tests)
    - [Partial Update](#partial-update)
    - [Customization](#customization)
    - [Troubleshoot CI Failure](#troubleshoot-ci-failure)
    - [Review Checklist](#review-checklist)

<!-- /TOC -->

# Before you Start

[Java Azure SDK Design Guidelines](https://azure.github.io/azure-sdk/java_introduction.html) is the overall design guideline of the data-plane SDK.
Make sure you are familiar with concepts such as "Service Client" and "Packaging".

Make sure you are familiar with Git and Maven, especially the [Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

Please also take a look at [[Protocol Methods|Protocol Methods - Evolving]] for an overview of the typical protocol methods from minimal data-plane client SDK.

:warning: If you use OpenAPI 2.0, please read [[Protocol Methods Quickstart with AutoRest]].

# Generate SDK

## Module folder in SDK repository

For `service`, it is usually your service name in [REST API specifications](https://github.com/Azure/azure-rest-api-specs). For instance, if the TypeSpec is under `specification/storage`, the service would normally be `storage`.

For `module`, please refer to [Namespace](https://azure.github.io/azure-sdk/java_introduction.html#namespaces) in Java Guideline. For example, if the namespace is `com.azure.storage.blob`, the module should be `azure-storage-blob`.

:ballot_box_with_check: Namespace is decided by [SDK arch board](https://github.com/Azure/azure-sdk/).

After `service` and `module`, the `output-dir` would be `<sdk-repository-dir>/sdk/<service>/<module>`. This is where the SDK code should be generated when you call `npx tsp compile`.

## Use SDK Generation Pipeline

:ballot_box_with_check:	It is recommended to configure TypeSpec package on [REST API specifications](https://github.com/Azure/azure-rest-api-specs). Please refer to [these guidelines](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/typespec-structure-guidelines.md).

Particularly, here is a sample for [`tspconfig.yaml`](https://github.com/Azure/azure-rest-api-specs/blob/main/specification/contosowidgetmanager/Contoso.WidgetManager/tspconfig.yaml).
Please make sure `service-dir`, `package-dir`, `namespace` (for typespec-java) is correctly configured.

- "parameters.service-dir.default" would be `sdk/<service>`
- "options.@azure-tools/typespec-java.package-dir" would be `<module>`

After configuration is completed, run the [SDK Generation Pipeline](https://dev.azure.com/azure-sdk/internal/_build?definitionId=7421) to generate the SDK.

You need to configure the path to the `tspconfig.yaml`, and the `api-version` of the service.
If the Pull Request of the service have not been merged, you can use the branch/tag or the commit ID to run the pipeline.

![Screenshot 2025-05-15 161507](https://github.com/user-attachments/assets/23cd847d-90bc-43b8-bde2-a0bacfcd63e3)

Here is an [example PR](https://github.com/Azure/azure-sdk-for-java/pull/45342) that is created by the SDK Generation Pipeline.

### Java specific options for `tspconfig.yaml`

- `generate-samples`: Default is `true`. Generates sample code with the SDK. See [Samples](#samples).
- `generate-tests`: Default is `true`. Generates test code with the SDK. See [Tests](#tests).
- `partial-update`: Default is `false`. Used for data-plane libraries. See [Partial Update](#partial-update).
- `service-name`: Used for ARM libraries. It is the name of the service. It will appear in the README.md and other places that refer to the service.

## First-time Code Generation in Local

:ballot_box_with_check: It is highly recommended to [Use SDK Generation Pipeline](#use-sdk-generation-pipeline), if this is first-time to generate SDK code.
The pipeline helps configure the versioning, POM, as well as the SDK release pipeline.

Ensure that [required development environment](#java-development-environment) is installed in local, before proceed.

In root of the SDK repository, invoke `tsp-client` to generate the code

```ps
tsp-client init --tsp-config <url-to-tspconfig-yaml>
```

Note that the URL to `tspconfig.yaml` must be on a commit ID, e.g.

```ps
tsp-client init --tsp-config https://github.com/Azure/azure-rest-api-specs/blob/b63d54b2c0e8b1d9685fa08f514743f7c7eda1b7/specification/contosowidgetmanager/Contoso.WidgetManager/tspconfig.yaml
```

:ballot_box_with_check: `tsp-client` can be installed globally via `npm install -g @azure-tools/typespec-client-generator-cli`.

The version of TypeSpec-Java is configured in [emitter-package.json](https://github.com/Azure/azure-sdk-for-java/blob/main/eng/emitter-package.json). Change it in local, if you would like to use a different version of `typespec-java`.

## Follow-up Code Generation in Local

If you modify the TypeSpec source, you may need to re-generate the SDK.
This could happen frequently when you do SDK arch board review, and reviewer might ask you to rename some TypeSpec models.

Ensure that [required development environment](#java-development-environment) is installed in local, before proceed.

In project directory (i.e. your current directory is `<sdk-repository-dir>/sdk/<service>/<module>`), invoke `tsp-client` to generate the code

```ps
tsp-client update
```

If you have not customized anything in the SDK, it is advised to delete `<output-dir>/src/main/java` folder, before re-generate with the same `tsp-client update`.

The reason is to avoid unused model/class get remained in Java source files, after TypeSpec source already renamed them to new name.

:ballot_box_with_check: If you would like to test with locally modified TypeSpec, invoke `tsp-client update` with `--save-inputs` option. This tells the command not to delete the "TempTypeSpecFiles" folder, therefore you can modify the TypeSpec and then run `tsp-client generate --save-inputs`. Remember that all changes in "TempTypeSpecFiles" folder would be temporary.

# Build

See [[Building]] and [[Adding a Module]].

See the [contributing guide](https://github.com/Azure/azure-sdk-for-java/blob/main/CONTRIBUTING.md).

Here is the list of files that you are required to modify/confirm for your new module.
- `eng/versioning/version_client.txt` for versioning
- `sdk/<service>/pom.xml` for project
- `sdk/<service>/ci.yml` for CI

# Install for Local Test

See [[Building]].
Install SDK to local maven repository:
`mvn install -f sdk/<service>/<module>/pom.xml -Dgpg.skip -Drevapi.skip -DskipTests`

Tips: Javadoc might fail if other than Java 11. If you see error message like "Error while generating Javadoc", you can add option `-Dmaven.javadoc.skip` to skip Javadoc.

See [Maven Getting Start Guide](https://maven.apache.org/guides/getting-started/index.html), if you would like to create a client that uses your SDK.
See `sdk/<service>/<module>/README.md` for adding the SDK to dependency.

# Improve SDK Documentation

There is many information about the SDK that TypeSpec-Java will never know. These can only be provided by a contributor.

### README

A minimal `README.md` is generated by TypeSpec-Java. Your first task will be improving it.

:ballot_box_with_check:	You would want to modify `[product_documentation]` to point to your service documentation.

If SDK uses an authentication other than Azure Active Directory, please include it in "Getting started" section, and provide a sample.

:ballot_box_with_check:	All URL link in README should be absolute. It is fine to comment out some link, if it will not appear in main branch until the merge of the PR (e.g. link to the source code of a sample).

It is recommended to run a spell checker, e.g. `cspell`, to make sure the README is in good quality.

### Samples

A blank Java sample file is generated as `ReadmeSamples.java`, which is synchronized with your README (see [Codesnippet Maven Plugin](https://github.com/Azure/azure-sdk-tools/blob/main/packages/java-packages/codesnippet-maven-plugin/README.md)).

Add your sample code between `// BEGIN: ...` and `// END: ...` in `ReadmeSamples.java`, and build the project, you will find your Examples section in README updated with the code.

A collection of generated Java sample files (based on `examples-dir` option) is generated under `<module>.generated` package. They might not be directly usable as runnable sample code, however you should get the basic idea on how code works, and may even modify some to be runnable.

:warning: If there is [Partial Update](#partial-update) or [Customization](#customization), the generated samples may not compile pass. This is expected. as we'd like dev only use them as reference. You are free to delete the `/generated` folder, if it causes trouble in the CI.

`generate-samples=false` in emitter options turns off the generated Java sample files.

An example of adding samples is demonstrated in this [commit](https://github.com/Azure/azure-sdk-for-java/pull/26473/commits/2258dbcaf2a8c5ba3f7f243cabf9cacc4055049d).

See [Guidelines](https://azure.github.io/azure-sdk/java_introduction.html#samples) for how to write a good sample.

### Tests

A `<client>TestBase` file and a collection of generated Java test files (based on `examples-dir` option) is generated under `<module>.generated` package.

`generate-tests=false` in emitter options turns off the generated Java test files.

See [Adding Tests](#adding-tests).

# Feature Checklist

### Authentication and credential

TypeSpec-Java supports OAuth2 and ApiKey authentication.

However, if service requires advanced solution (for example, JWT claim or HMAC-SHA256 authentication scheme), you are responsible to provide the implementation (usually as a subclass of `HttpPipelinePolicy`), and customize the `ClientBuilder`.

### Long-running operation

TypeSpec-Java supports a [default chained polling strategy](https://azuresdkdocs.blob.core.windows.net/$web/java/azure-core/latest/com/azure/core/util/polling/DefaultPollingStrategy.html) for long-running operation.

It supports [status monitor LRO](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#long-running-operations-with-status-monitor) and simple `Location`-header-based LRO.
It does not support the outdated [resource based LRO](https://github.com/microsoft/api-guidelines/blob/d41b4ec872458e7b399b65fbed54ed5e5dd42209/azure/Guidelines.md#resource-based-long-running-operations).

If service uses non-supported or non-standard LRO, you can contact Java SDK for guidance on the implementation of a specialized polling strategy, and customization.

### File upload

TypeSpec-Java supports `application/octet-stream`, but it does not support `multipart/form-data`. An [issue](https://github.com/Azure/azure-sdk-for-java/issues/8702) in `azure-core` tracks the status of the feature.

# Review API Documentation

Generate Javadoc:
`mvn javadoc:javadoc -f sdk/<service>/<module>/pom.xml`

Review the generated API documentation `sdk/<service>/<module>/target/site/apidocs/index.html`

# Improve SDK Code

Certain customization (particularly, renaming) can be done via `client.tsp`, see [Typespec documentations](https://azure.github.io/typespec-azure/docs/howtos/DataPlane%20Generation%20-%20DPG/04renaming).

`ClientBuilder`, `Client`, `AsyncClient` is the user-facing API surface that you might be interested to improve.
See [Partial Update](#partial-update) and [Customization](#customization).

# Code Review

Code review happens on 2 places.

One is the usual GitHub pull request, for developers.
Please start with a "draft pull request", and make a round of self-review according to [Review Checklist](#review-checklist).

After completed the checklist, make it "ready to review". Comment `@Azure/dpg-devs for awareness` in PR to loop in SDK developers for review.

Another is the [apiview](https://apiview.dev/), for architects.
GitHub pull request (PR) should automatically trigger the apiview.
If this does not happen, upload one manually:
1. [Build the SDK](#build).
2. Login [apiview](https://apiview.dev/) with GitHub account.
3. "Create review" at top-left corner.
4. "Browse" and upload `sdk/<service>/<module>/target/<module>-<version>-sources.jar`, and comment the result link in PR. If you did not find the source jar in step 4, run `mvn source:jar`.

# Package Release

See [Release SDK](https://aka.ms/azsdk/releases/partnerinfo).

## Prepare Release Script

In particular, you need to follow "Review release documentation" and "mark your package as in release".

Before running the "Prepare-Release.ps1" script, make sure your CHANGELOG.md is correct. Except for first release, it should contain following text on dependency updates.
```markdown
### Other Changes

#### Dependency Updates

- Upgraded `azure-core` from `1.32.0` to version `1.33.0`.
- Upgraded `azure-core-http-netty` from `1.12.5` to version `1.12.6`.
```

After running the script, check the "release date" and make sure it is your scheduled release date.

For first release, the CHANGELOG.md may look like this.
```markdown
# Release History

## 1.0.0-beta.1 ({release date})

- {describe the client library}

### Features Added

- {describe the features}
```

## Merge Increment Versions PR

After package release, one will see an "Increment versions for <service> releases" [PR](https://github.com/Azure/azure-sdk-for-java/pulls). Please ping this PR to SDK developers to approve and merge.

# Appendix

## Java Development Environment

### Windows

Download [Java](https://www.microsoft.com/openjdk) (recommend version 21), install.

Download [Maven](https://maven.apache.org/), unpack, set to PATH.

Download [Node.js](https://nodejs.org/en/) (recommend version 22), install.

Install [tsp-client](https://github.com/Azure/azure-sdk-tools/tree/main/tools/tsp-client).

Optional for Git:
- Download [Git](https://gitforwindows.org/), install.

### Linux with APT

```
sudo apt -y install openjdk-17-jdk

sudo apt -y install maven

curl -sL https://deb.nodesource.com/setup_16.x | sudo bash -
sudo apt -y install nodejs

npm install -g @azure-tools/typespec-client-generator-cli
```

## Adding Tests

Adding runnable tests requires both a good understanding of the service, and the knowledge of the client and test framework.
Feel free to contact SDK developers, if you encountered issues on client or test framework.

### Test environment

Before testing the client, it is recommended that you prepare a Bicep or ARM template (or code, or CLI script, equivalent to the ARM template) that creates all required Azure resources and assigns necessary RBAC for your client.
This ARM template will be very helpful for you to re-run the tests after version update, or for other developers to create their test environment.

:warning: One may see exception `java.lang.IllegalAccessError: class com.azure.core.http.netty.NettyAsyncHttpClient (in unnamed module) cannot access class ...` when running tests in IDE. In this case, one can temporary delete the `src/main/java/module-info.java` file and try again.

### Client authentication

If your service does not support connection string or API key authentication, it would likely use AzureAD OAuth2 token for authentication.
A common solution is to provide an [application and its service principal](https://docs.microsoft.com/azure/active-directory/develop/app-objects-and-service-principals) and to provide RBAC to the service principal for the access to the Azure resource of your service.

Client requires following 3 environment variables for the service principal using client ID/secret for authentication:
```
AZURE_TENANT_ID
AZURE_CLIENT_ID
AZURE_CLIENT_SECRET
```

On Linux, you can call `export`:
```
export AZURE_TENANT_ID=<tenant_id>
export AZURE_CLIENT_ID=<client_id>
export AZURE_CLIENT_SECRET=<client_secret>
```
On Windows, it is `set`.

### Live tests

Live tests require one more environment variable:
```
export AZURE_TEST_MODE=LIVE
```

TypeSpec-Java already provided you the generated Java test files at `sdk/<service>/<module>/src/test/java/<namespace>/generated` folder, and a `<client>TestBase` class.
You should double check the `beforeTest()` method in `<client>TestBase` class, and modify it if necessary.

A sample `<client>TestBase` class can be found [here](https://github.com/Azure/azure-sdk-for-java/blob/935bdf975d0027fa45d40aa175fead4f5721c2dd/sdk/devcenter/azure-developer-devcenter/src/test/java/com/azure/developer/devcenter/generated/DevCenterClientTestBase.java).
The "Client" is configured different for different test mode. For "PLAYBACK", it uses a mock `TokenCredential` and a playback `HttpClient`; for "RECORD", it uses a record `HttpPolicy`; for "LIVE", it uses what customer would use.

It is recommended to copy the test files you would like to modify and use to `sdk/<service>/<module>/src/test/java/<namespace>` folder.

It is common for you to put configuration from your test environment to the code, as long as they are not a secret.
Alternatively, you can keep rely on `Configuration.getGlobalConfiguration().get("<env_variable>")` and define a few additional environment variables.

After you settle down the `builder`, you can decide which REST APIs you want to test, and write the code and verification in the `testClient()` method.
The generated samples under `<module>.generated` package can be used as reference for your test code.

After you finish the test code, call `mvn test` under `sdk/<service>/<module>` to execute the tests.
If everything works fine, you will see following log.

```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.776 s - in com.azure.messaging.webpubsub.ClientTests
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

An example of adding live tests is demonstrated in this [commit](https://github.com/Azure/azure-sdk-for-java/pull/27647/commits/8471797165c804a9e5601e61ba3e33783c94ae31).

### Record/playback tests

The live tests only run when environment variable `AZURE_TEST_MODE` is set to `LIVE`, and hence it is usually run manually.

Next step, you will convert the live tests to record/playback tests.

:warning: Record/playback tests MUST use the [Test Proxy](https://github.com/Azure/azure-sdk-tools/blob/main/tools/test-proxy/Azure.Sdk.Tools.TestProxy/README.md) tool.
If your previous tests is recorded in repository, please follow [Test Proxy Migration](https://github.com/Azure/azure-sdk-for-java/wiki/Test-Proxy-Migration).

:warning: Use `TestBase.setPlaybackSyncPollerPollInterval` on the `SyncPoller` instance, if your test involves long-running operation API.

#### Record

Firstly, the HTTP requests in the tests need to be recorded.

Remove `@DoNotRecord(skipInPlayback = true)` annotation in `ClientTests.java`.
And set environment variable `AZURE_TEST_MODE` to `RECORD`:
```
export AZURE_TEST_MODE=RECORD
```

Then call `mvn test` as if this is live tests.

Please follow this [guide](https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/core/azure-core-test#run-and-record-tests) on updating the test recordings.

:ballot_box_with_check: Permission is required for updating the asserts repository. If you failed in `test-proxy push`, please [join a partner write team](https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/785/Externalizing-Recordings-(Asset-Sync)?anchor=permissions-to-%60azure/azure-sdk-assets%60).

#### Playback

These recorded tests can now be run in playback mode automatically (it can be run locally via the same `mvn test` call, by setting environment variable `AZURE_TEST_MODE` to `PLAYBACK`).

Be aware that in playback mode during continuous integration, there is no test environment nor environment variables available. Hence if you rely on `Configuration.getGlobalConfiguration().get("<env_variable>")`, make sure you provide a second parameter as the default value, for the case when `<env_variable>` is not available.

### Enable test coverage

Modify pom.xml to enable test coverage.

```diff
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
-    <jacoco.skip>true</jacoco.skip>
  </properties>
```

At beta, one can use a lower minimum coverage.

## Partial Update

You can in-place modify the generated code, and TypeSpec-Java will keep the hand-written code intact when it re-generates the SDK.

The user-facing API is of pattern:

```java
FooClient client = new FooClientBuilder()
    .endpoint(...)
    .credential(new DefaultAzureCredentialBuilder().build())
    .buildClient();

FooAsyncClient asyncClient = new FooClientBuilder()
    .endpoint(...)
    .credential(new DefaultAzureCredentialBuilder().build())
    .buildAsyncClient();
```

And the classes involved is `FooClient`, `FooAsyncClient`, and `FooClientBuilder`.

All of these classes, as well as classes under `models` package can be customized in-place, to enhance the usability of the SDK, or to add new feature.

Javadoc in `package-info.java` can be customized in-place.

You can add new class variables and new class methods to these classes.
With `partial-update` option in emitter options, new code generated via TypeSpec-Java will not override your change.

```diff
  "@azure-tools/typespec-java":
    package-dir: "azure-contoso-widgetmanager"
    namespace: com.azure.contoso.widgetmanager
+    partial-update: true
```

For modifying the signature or the implementation of a class method, please remove the `@Generated` annotation, so TypeSpec-Java can recognize that you have modified the method.

If you would like to remove a class method, simply make the method package private, so it is not exposed to customer. Also you need to remove the `@Generated` annotation.

It is advised that you keep the modifications simple.
If certain feature requires complicated code, it is better to put the implementation code in some other classes within `implementation` package, and only add the public class method and invocation in these `Client` or `ClientBuilder` classes.

Here are a few [examples](https://github.com/Azure/autorest.java/blob/main/docs/generate/dataplane-customization.md).

### Formatter

TypeSpec-Java will format the Java file.

`<!-- @formatter:off -->` and `<!-- @formatter:on -->` can be added to a block of Javadoc to disable the formatter.

`// @formatter:off` and `// @formatter:on` can be added to a block of code to disable the formatter.

## Customization

The customization is an advanced feature, that requires developer to code the customization that may modify the abstract syntax tree directly.

It is usually used on customization on class annotation or class signature, where [Partial Update](#partial-update) `@Generated` annotation is not able to exactly specify.

You can add the `customization-class` option in emitter options. TypeSpec-Java will load and compile the class, and execute it to modify the generated code.

```diff
  "@azure-tools/typespec-java":
    package-dir: "azure-contoso-widgetmanager"
    namespace: com.azure.contoso.widgetmanager
+    customization-class: customization/src/main/java/MyCustomization.java
```

Here is an [example](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/communication/azure-communication-jobrouter/customization/src/main/java/JobRouterSdkCustomization.java) of the customization code that modifies the class signature.

:warning: At present, customization may fail due to certain caching problem. Deleting the "autorest-java-language-server" folder under system temporary folder (typically `\Users\<user>\AppData\Local\Temp` on Windows) may solve the problem.

## Troubleshoot CI Failure

Check "Build" and "Analyze" first, the "Test"s.

Make sure the branch of the PR is updated from latest main branch.

It helps to run `mvn clean verify` locally, before checking CI failure.

### Verify versions in POM files

See the [contributing guide on versioning](https://github.com/Azure/azure-sdk-for-java/blob/main/CONTRIBUTING.md#versions-and-versioning).

TLDR: run `python eng/versioning/update_versions.py --ut library --bt client --sr`

### Check spelling

Fix spelling in code or in markdown.

Suppression at `.vscode/cspell.json`.

### Verify Readmes / Verify sample metadata / Verify ChangeLogEntry

Fix corresponding files.

For sample metadata error "invalid slug", see [Taxonomies for Learn](https://review.learn.microsoft.com/help/platform/metadata-taxonomies). Update [Test-SampleMetadata.ps1 script](https://github.com/Azure/azure-sdk-tools/blob/main/eng/common/scripts/Test-SampleMetadata.ps1) after Taxonomies added.

### Run SpotBugs, Checkstyle, RevApi, and Javadoc

Fix code for SpotBugs, Checkstyle, and Javadoc.

If you run it locally, make sure your [build tool](https://github.com/Azure/azure-sdk-for-java/wiki/Building#installing-the-build-tools) is re-installed.

Avoid breaking changes for RevApi.

Suppression at `eng/code-quality-reports/src/main/resources`.

### Verify TypeSpec Code Generation

The generated code maybe outdated. Generate it again with [command line](#use-typespec-defined-in-rest-api-specifications).

### Run tests for From Source run

Besides test failure, it could also be caused by insufficient test coverage.
```
[WARNING] Rule violated for bundle azure-ai-anomalydetector: lines covered ratio is 0.21, but expected minimum is 0.40
[WARNING] Rule violated for bundle azure-ai-anomalydetector: branches covered ratio is 0.27, but expected minimum is 0.30
```

For beta SDK, you are allowed to lower the minimum coverage, by adding following Jacoco settings in pom.xml.
```diff
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
+    <jacoco.min.linecoverage>0.2</jacoco.min.linecoverage>
+    <jacoco.min.branchcoverage>0.2</jacoco.min.branchcoverage> 
  </properties>
```

For GA SDK, it is expected to follow the default coverage, which is 0.40 for line coverage, 0.30 for branch coverage.

## Review Checklist

For first-time onboard:
- Namespace is approved by SDK arch board review. It helps to comment the link to SDK arch board review PR.
- Related file for [Build](#build) is added or updated.
- [If no CI run] Comment `/azp run prepare-pipelines` in PR, to create the DevOps CI pipeline (contact SDK developers, if you cannot run it).
- [If no CI run] Comment `/azp run java - <service> - ci` in PR, to start the newly created CI pipeline.

Common for any PR:
- CI pass. See [Troubleshoot CI Failure](#troubleshoot-ci-failure).
- `README.md` has correct description of the client library and service, including "Getting started" section, "Key Concept" section, and "Example" section. All link should be provided, and no locale (e.g. "en-us") is allowed in any link.
- Sample code in `README.md` must be in a Java file under `samples` folder, and synchronized via [Codesnippet Maven Plugin](https://github.com/Azure/azure-sdk-tools/blob/main/packages/java-packages/codesnippet-maven-plugin/README.md).
- Samples and tests are included. See [Guidelines](https://azure.github.io/azure-sdk/java_introduction.html#samples) for how to write a good sample.
- Tests must use `TestBase.setPlaybackSyncPollerPollInterval` on long-running operation API.
- Test recordings does not contain "secret" ("Build Compliance" CI likely able to flag it).

For PR with GA (e.g. 1.0.0) release:
- `README.md` and samples must be of high quality.
- Good test coverage. It is recommended that every operation is covered in tests.
