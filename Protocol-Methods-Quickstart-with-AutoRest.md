<!-- TOC depthfrom:1 depthto:2 orderedlist:false updateonsave:false withlinks:true -->

- [Before you Start](#before-you-start)
- [Generate SDK](#generate-sdk)
    - [Use Python script for first-time code generation](#use-python-script-for-first-time-code-generation)
    - [Use Azure pipeline for first-time code generation](#use-azure-pipeline-for-first-time-code-generation)
    - [Follow-up code generation](#follow-up-code-generation)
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
    - [Java Development Environment and AutoRest](#java-development-environment-and-autorest)
    - [AutoRest configuration in SDK repository](#autorest-configuration-in-sdk-repository)
    - [Adding Tests](#adding-tests)
    - [Partial Update](#partial-update)
    - [Troubleshoot CI Failure](#troubleshoot-ci-failure)

<!-- /TOC -->

# Before you Start

[Java Azure SDK Design Guidelines](https://azure.github.io/azure-sdk/java_introduction.html) is the overall design guideline of the data-plane SDK.
Make sure you are familiar with concepts such as "Service Client" and "Packaging".

Make sure you are familiar with Git and Maven, especially the [Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).

Please also take a look at [[Protocol Methods|Protocol Methods - Evolving]] on the overview of the typical protocol methods from minimal data-plane client SDK.

:warning: Note that if this is not the first time you generate Java SDK code, please go directly to [Follow-up code generation](#follow-up-code-generation).

# Generate SDK

You can choose from
1. [Python script](#use-python-script-for-first-time-code-generation), Java developer environment required
2. [Azure pipeline](#use-azure-pipeline-for-first-time-code-generation)

to create your first data-plane client SDK.

:ballot_box_with_check: If you have access to the Azure pipeline, it is recommended to use the pipeline.

If you already have SDK generated, but want to update it (for example, when swagger specification updated, or new api-version added), please see [Follow-up code generation](#follow-up-code-generation).

## Use Python script for first-time code generation

A [Python script](https://github.com/Azure/azure-sdk-for-java/blob/main/eng/mgmt/automation/generate_data.py) in Azure SDK for Java can help generate a minimal data-plane client SDK from [OpenAPI 2.0 specification](https://swagger.io/specification/v2/).

Please see [[Working with AutoRest]] for the installation of `autorest` CLI.
It also requires the installation of Node.js 16 or above, Java 8 or above, and Python 3.

Python package `PyYAML` and `requests` is required to be installed, e.g. via `pip3 install --upgrade PyYAML requests`.

If you are new to Java development environment, see [Java Development Environment](#java-development-environment-and-autorest) for details.

:ballot_box_with_check: Required options from user:
- `spec-readme`: URL to README.md, which have OpenAPI 2.0 specification JSON as `input-file` in default `tag`. It is recommended over the `input-file` option below, as the README.md potentially includes more configurations like `security` and `title`.
- `input-file`: URL to OpenAPI 2.0 specification JSON as input file.
- `service`: Service name under `sdk/`, sample: `storage`.
- `module`: Module name under `sdk/<service>/`, sample: `azure-storage-blob`.

Optional options:
- `security`: Credential types, sample: `AADToken` for AAD credential for OAuth 2.0 authentication. See [Authentication in AutoRest](https://github.com/Azure/autorest/blob/main/docs/generate/authentication.md), and we recommend service to define them in OpenAPI.
- `security-scopes`: OAuth 2.0 scopes, required if security includes `AADToken`.
- `title`: Client name. The name should always ends with "Client", sample: `BlobClient`, which results in `BlobServiceVersion` as service version class.

For `service`, it is usually your service name in [REST API specifications](https://github.com/Azure/azure-rest-api-specs). For instance, if the JSON is under `specification/storage`, the service would normally be `storage`.

For `module`, please refer to [Namespace](https://azure.github.io/azure-sdk/java_introduction.html#namespaces) in Java Guideline. For example, if the namespace is `com.azure.storage.blob`, the module should be `azure-storage-blob`.

:ballot_box_with_check: Namespace is decided by [SDK arch board](https://github.com/Azure/azure-sdk/).

As an example,
```
python eng/mgmt/automation/generate_data.py --spec-readme https://raw.githubusercontent.com/Azure/azure-rest-api-specs/main/specification/purview/data-plane/Azure.Analytics.Purview.Account/readme.md --service=purview --module=azure-analytics-purview-account
```

This will generate the SDK under `sdk/purview/azure-analytics-purview-account`. And your follow-up work will mostly happen in this SDK folder.

Tips: The Python script also builds and verifies the generated project. It is possible that the verification fails due to Java code quality requirements. See [Build](#build) section on how to fix.

## Use Azure pipeline for first-time code generation

There is an internal pipeline [java - data-plane generator](https://dev.azure.com/azure-sdk/internal/_build?definitionId=3590), which invokes the the Python script, generate the code, and create pull request of the generated SDK.

It takes similar input parameters as the script, e.g. `SPEC_README`/`INPUT_FILE` variable for `spec-readme`/`input-file` option, `SERVICE` and `MODULE` variable for `service` and `module` option.

A draft pull request will be created at [pull requests](https://github.com/Azure/azure-sdk-for-java/pulls), named as `[Automation] Generate Data-plane SDK for <module>`.
Here is an example PR created by the pipeline: https://github.com/Azure/azure-sdk-for-java/pull/28336

## Follow-up code generation

An AutoRest configuration file is generated at `sdk/<service>/<module>/swagger/readme.md` during the first-time code generation. You can now edit it, and generate code through this configuration file.

If you have not installed the AutoRest, please see [[Working with AutoRest]] for the installation of `autorest` CLI.
It requires the installation of Node.js 16 or above.

As an example,
`autorest --version=3.9.3 --use=@autorest/java@4.1.17 sdk/<service>/<module>/swagger/readme.md`

:ballot_box_with_check:	It is advised to use the latest version of `@autorest/java` extension (see [AutoRest.Java Release](https://github.com/Azure/autorest.java/releases)).

See [AutoRest flags](https://github.com/Azure/autorest/tree/main/docs/generate), and [Java Data-Plane Client](https://github.com/Azure/autorest.java/blob/main/docs/generate/dataplane.md) for details.

All possible Java flags can be found either from `autorest --help --java`, or from [AutoRest.Java readme](https://github.com/Azure/autorest.java#settings).

# Build

See [[Building]] and [[Adding a Module]].

See the [contributing guide](https://github.com/Azure/azure-sdk-for-java/blob/main/CONTRIBUTING.md).

Here is the list of files that you are required to modify/confirm for your new module.
- `eng/versioning/version_client.txt` for versioning
- `sdk/<service>/pom.xml` for project
- `sdk/<service>/ci.yml` for CI

The Azure pipeline or Python script automatically created/modified these files for you. However, it is still advised that you double check them.

# Install for Local Test

See [[Building]].
Install SDK to local maven repository:
`mvn install -f sdk/<service>/<module>/pom.xml -Dgpg.skip -Drevapi.skip -DskipTests`

Tips: Javadoc might fail if other than Java 11. If you see error message like "Error while generating Javadoc", you can add option `-Dmaven.javadoc.skip` to skip Javadoc.

See [Maven Getting Start Guide](https://maven.apache.org/guides/getting-started/index.html), if you would like to create a client that uses your SDK.
See `sdk/<service>/<module>/README.md` for adding the SDK to dependency.

# Improve SDK Documentation

There is many information about the SDK that AutoRest will never know. These can only be provided by a contributor.

### README

A minimal `README.md` is generated by AutoRest. Your first task will be improving it.

:ballot_box_with_check:	You would want to modify `[product_documentation]` to point to your service documentation.

### Samples

A blank Java sample file is generated as `ReadmeSamples.java`, which is synchronized with your README (see [Codesnippet Maven Plugin](https://github.com/Azure/azure-sdk-tools/blob/main/packages/java-packages/codesnippet-maven-plugin/README.md)).

Add your sample code between `// BEGIN: ...` and `// END: ...` in `ReadmeSamples.java`, and build the project, you will find your Examples section in README updated with the code.

A collection of generated Java sample files (based on `x-ms-examples` in OpenAPI specs) is generated under `<module>.generated` package. They might not be directly usable as runnable sample codes, however you should get the basic idea on how code works, and may even modify some to be runnable.

An example of adding samples is demonstrated in this [commit](https://github.com/Azure/azure-sdk-for-java/pull/26473/commits/2258dbcaf2a8c5ba3f7f243cabf9cacc4055049d).

### Tests

A `<client>TestBase` file and a collection of generated Java test files (based on `x-ms-examples` in OpenAPI specs) is generated under `<module>.generated` package.

See [Adding Tests](#adding-tests).

# Feature Checklist

### Authentication and credential

AutoRest supports [OAuth2 and ApiKey authentication](https://github.com/Azure/autorest/blob/main/docs/generate/authentication.md).

However, if service requires advanced solution (for example, JWT claim or HMAC-SHA256 authentication scheme), you are responsible to provide the implementation (usually as a subclass of `HttpPipelinePolicy`), and customize the `ClientBuilder`.

### Long-running operation

AutoRest.Java supports a [default chained polling strategy](https://azuresdkdocs.blob.core.windows.net/$web/java/azure-core/latest/com/azure/core/util/polling/DefaultPollingStrategy.html) for long-running operation.

It supports [status monitor LRO](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#long-running-operations-with-status-monitor) and simple `Location`-header-based LRO.
It does not support the outdated [resource based LRO](https://github.com/microsoft/api-guidelines/blob/d41b4ec872458e7b399b65fbed54ed5e5dd42209/azure/Guidelines.md#resource-based-long-running-operations).

If service uses non-supported or non-standard LRO, you can contact Java SDK for guidance on the implementation of a specialized polling strategy, and customization in `swagger/readme.md`.

### File upload

AutoRest.Java supports `application/octet-stream`, but it does not support `multipart/form-data`. An [issue](https://github.com/Azure/azure-sdk-for-java/issues/8702) in `azure-core` tracks the status of the feature.

# Review API Documentation

Generate Javadoc:
`mvn javadoc:javadoc -f sdk/<service>/<module>/pom.xml`

Review the generated API documentation `sdk/<service>/<module>/target/site/apidocs/index.html`

# Improve SDK Code

`ClientBuilder`, `Client`, `AsyncClient` is the user-facing API surface that you might be interested to improve.
See [Partial Update](#partial-update) and [Customization](https://github.com/Azure/autorest.java/blob/main/docs/generate/dataplane-customization.md).

# Code Review

Code review happens on 2 places.

One is the usual GitHub pull request, for developers.

Another is the [apiview](https://apiview.dev/), for architects.
GitHub pull request should automatically trigger the apiview.
If this does not happen, upload one manually:
1. [Build the SDK](#build).
2. Login [apiview](https://apiview.dev/) with GitHub account.
3. "Create review" at top-left corner.
4. "Browse" and upload `sdk/<service>/<module>/target/<module>-<version>-sources.jar`, and comment the result link in PR. If you did not find the source jar in step 4, run `mvn source:jar`.

Comment `@Azure/dpg-devs for awareness` in PR to loop in SDK developers for review.

# Package Release

See [Release Checklist](https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/8/Release-Checklist?anchor=prepare-release-script).

## Prepare Release Script

In particular, you need to follow "Prepare Release Script" and make another "prepare release" PR.

Before running the script, make sure your CHANGELOG.md is correct. Except for first release, it should contain following text on dependency updates.
```markdown
### Other Changes

#### Dependency Updates

- Upgraded `azure-core` from `1.32.0` to version `1.33.0`.
- Upgraded `azure-core-http-netty` from `1.12.5` to version `1.12.6`.
```

After running the script, check the "release date" and make sure it is your scheduled release date.

## Merge Increment Versions PR

After package release, one will see an "Increment versions for <service> releases" [PR](https://github.com/Azure/azure-sdk-for-java/pulls). Please ping the PR to SDK developer to approve and merge.

# Appendix

## Java Development Environment and AutoRest

### Windows

Download [Java](https://www.microsoft.com/openjdk), install.

Download [Maven](https://maven.apache.org/), unpack, set to PATH.

Download [Node.js](https://nodejs.org/en/), install.

Install AutoRest with `npm install -g autorest` in command line.

Optional for Git and Python:
- Download [Git](https://gitforwindows.org/), install.
- Download [Python](https://www.anaconda.com/products/individual), install.

### Linux with APT

```
sudo apt -y install openjdk-17-jdk

sudo apt -y install maven

curl -sL https://deb.nodesource.com/setup_16.x | sudo bash -
sudo apt -y install nodejs

npm install -g autorest

sudo apt -y install python3
sudo apt -y install python3-pip
pip3 install --upgrade wheel
pip3 install --upgrade PyYAML requests
```

## AutoRest configuration in SDK repository

Prepare the same AutoRest configuration at `sdk/<service>/<module>/swagger/readme.java.md`.
In addition to the required flags, do add `input-file` flag pointing to your OpenAPI specs.

Then use [Use Python script for first-time code generation](#use-python-script-for-first-time-code-generation) to generate the SDK.

## Adding Tests

Adding runnable tests requires both a good understanding of the service, and the knowledge of the client and test framework.
Feel free to contact SDK developers, if you encountered issues on client or test framework.

### Test environment

Before testing the client, it is recommended that you prepare a Bicep or ARM template (or code, or CLI script, equivalent to the ARM template) that creates all required Azure resources and assigns necessary RBAC for your client.
This ARM template will be very helpful for you to re-run the tests after version update, or for other developers to create their test environment.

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

AutoRest.Java already provided you the generated Java test files at `sdk/<service>/<module>/src/test/java/<namespace>/generated` folder, and a `<client>TestBase` class.
You should double check the `beforeTest()` method in `<client>TestBase` class, and modify it if necessary.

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

Firstly, the tests need to be recorded.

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

Since `autorest/java@4.0.42` and with `partial-update` option, you can in-place modify the generated code, and AutoRest.Java will keep the hand-written code intact when it re-generates the SDK.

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

All of these classes can be customized in-place, to enhance the usability of the SDK, or to add new feature.

You can add new class variables and new class methods to these classes, and with `partial-update` option in `swagger/README.md`, new code generated via AutoRest will not override your change.

For modifying the signature or the implementation of a class method, please remove the `@Generated` annotation, so AutoRest.Java can recognize that you have modified the method.

If you would like to remove a class method, simply make the method package private, so it is not exposed to customer. Also you need to remove the `@Generated` annotation.

It is advised that you keep the modifications simple.
If certain feature requires complicated code, it is better to put the implementation code in some other classes within `implementation` package, and only add the public class method and invocation in these `Client` or `ClientBuilder` classes.

## Troubleshoot CI Failure

Check "Build" and "Analyze" first, the "Test"s.

It helps to run `mvn clean verify` locally, before checking CI failure.

### Verify versions in POM files

See the [contributing guide on versioning](https://github.com/Azure/azure-sdk-for-java/blob/main/CONTRIBUTING.md#versions-and-versioning).

TLDR: run `python eng/versioning/update_versions.py --ut library --bt client --sr`

### Check spelling

Fix spelling in code or in markdown.

Suppression at `.vscode/cspell.json`.

### Verify Readmes / Verify sample metadata / Verify ChangeLogEntry

Fix corresponding files.

### Run SpotBugs, Checkstyle, RevApi, and Javadoc

Fix code for SpotBugs, Checkstyle, and Javadoc.

If you run it locally, make sure your [build tool](https://github.com/Azure/azure-sdk-for-java/wiki/Building#installing-the-build-tools) is re-installed.

Avoid breaking changes for RevApi.

Suppression at `eng/code-quality-reports/src/main/resources`.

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
