# Before you Start

[Java Azure SDK Design Guidelines](https://azure.github.io/azure-sdk/java_introduction.html) is the overall design guideline of the data-plane SDK.
Make sure you are familiar with concepts such as "Service Client" and "Packaging".

Please also take a look at [[Protocol Methods|Protocol Methods - Evolving]] on the overview of the typical protocol methods from minimal data-plane client SDK.

# Prepare AutoRest Configuration

:warning: Note that if this is not the first time you generate Java SDK code, please go directly to [Follow-up code generation](#follow-up-code-generation), as the AutoRest configuration should already be prepared. Do check with team about the location of the configuration file.

The `readme.md` in [azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs) repository serves as the configuration for AutoRest.
See [readme.md for SDK packages](https://github.com/Azure/autorest/blob/main/docs/openapi/howto/archboard_feedback.md#need-for-moreless-sdk-packages) for the recommended folder structure.

:ballot_box_with_check:	For Java SDK, make sure you have enabled `azure-sdk-for-java` in [readme.md swagger-to-sdk](https://github.com/Azure/azure-rest-api-specs/blob/main/documentation/samplefiles/samplereadme.md#swagger-to-sdk).

:ballot_box_with_check:	A `readme.java.md` is required to be configured.
Here is an [example](https://github.com/Azure/azure-rest-api-specs/pull/18696/files).
Make sure `## Java` is written in it, so that AutoRest recognize it as configuration for Java.

### Required flags, and highly recommended flags

:ballot_box_with_check:	First 3 lines is required. Namespace and artifact ID is usually decided by [SDK arch board](https://github.com/Azure/azure-sdk/issues).
```yaml
output-folder: $(java-sdks-folder)/sdk/purview/azure-analytics-purview-account
data-plane: true
namespace: com.azure.analytics.purview.account
```

Next 2 lines is highly recommended. It specifies the service name and all compatible service api-versions. Latest api-version should be the first item in array.
```yaml
service-name: PurviewAccount
service-versions:
  - 2019-11-01-preview
```

Last 2 lines is optional and could be useful for developer. It generates tests and samples for reference.
```yaml
generate-samples: true
generate-tests: true
```

### Optional flags

Flag for partial update (see [Partial Update](#partial-update)).
Add it after you start customizing the code.
```yaml
partial-update: true
```

Flag for authentication (see [Authentication](https://github.com/Azure/autorest/blob/main/docs/generate/authentication.md)).
Usually, at least one of `AADToken` or `AzureKey` is required to be defined in swagger, or configured here.
```yaml
security:
  - AADToken
  - AzureKey
security-scopes: <oauth2_scope>
security-header-name: <azure_key_header_name>
```

Flag of `tag` or `input-file`. They are not required if they have already be configured in `readme.md`. However, they are required if `readme.md` is not provided, or not having the specific value as required by SDK.
```yaml
tag: package-2019-11-01-preview

input-file: https://raw.githubusercontent.com/Azure/azure-rest-api-specs/main/specification/purview/data-plane/Azure.Analytics.Purview.Account/preview/2019-11-01-preview/account.json
```

See [AutoRest flags](https://github.com/Azure/autorest/tree/main/docs/generate), and [Java Data-Plane Client](https://github.com/Azure/autorest.java/blob/main/docs/generate/dataplane.md) for details.

All possible Java flags can be found either from `autorest --help --java`, or from [AutoRest.Java readme](https://github.com/Azure/autorest.java#settings).

:warning: Alternatively, if you cannot configure `readme.md` and `readme.java.md` in azure-rest-api-specs repository, you can opt for configuration in SDK repository.
See [AutoRest configuration in SDK repository](#autorest-configuration-in-sdk-repository).

# Generate SDK

:ballot_box_with_check:	If you make pull request with the prepared configuration, CI sdk-automation in the pull request will generate Java data-plane client SDK and create pull request on [azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) repository for you.
You can fork that git branch of the pull request as your own code.

If you do not use CI sdk-automation, you can choose from
1. [Python script](#use-python-script-for-first-time-code-generation), Java developer environment required
2. [Azure pipeline](#use-azure-pipeline-for-first-time-code-generation)

to create your first data-plane client SDK.
If you have access to the Azure pipeline, it is recommended to use it.

If you already have SDK generated, but want to update it (for example, when swagger specification updated, or new api-version added), please see [Follow-up code generation](#follow-up-code-generation).

## Use Python script for first-time code generation

A [Python script](https://github.com/Azure/azure-sdk-for-java/blob/main/eng/mgmt/automation/generate_data.py) in Azure SDK for Java can help generate a minimal data-plane client SDK from [OpenAPI 2.0 specification](https://swagger.io/specification/v2/).

Please see [[Working with AutoRest]] for the installation of `autorest` CLI.
It also requires the installation of Node.js 12 or above, Java 8 or above, and Python 3.

Python package `PyYAML` and `requests` is required to be installed, e.g. via `pip3 install --upgrade PyYAML requests`.

If you are new to Java development environment, see [Java Development Environment](#java-development-environment-and-autorest) for details.

As an example, with configuration as `readme.md`,
```
python eng/mgmt/automation/generate_data.py --readme=https://raw.githubusercontent.com/Azure/azure-rest-api-specs/b4073323f7d83b5ff841ae31fbc5e1fe058d5a18/specification/purview/data-plane/Azure.Analytics.Purview.Account/readme.md
```

This will generate the SDK under `sdk/purview/azure-analytics-purview-account`. And your follow-up work will mostly happen in this SDK folder.

Tips: The Python script also builds and verifies the generated project. It is possible that the verification fails due to Java code quality requirements. See [Build](#build) section on how to fix.

## Use Azure pipeline for first-time code generation

There is an internal pipeline [java - data-plane generator](https://dev.azure.com/azure-sdk/internal/_build?definitionId=3590), which invokes the the Python script, generate the code, and create pull request of the generated SDK.

It takes similar input parameters as the script, e.g. `README` variable for `readme` option.

A draft pull request will be created at [pull requests](https://github.com/Azure/azure-sdk-for-java/pulls), named as `[Automation] Generate Data-plane SDK for <module>`.
Here is an example PR created by the pipeline: https://github.com/Azure/azure-sdk-for-java/pull/28336

## Follow-up code generation

If you have configured `readme.java.md` as [recommended](#prepare-autorest-configuration), CI sdk-automation in the pull request will continue re-generate the Java SDK upon every commit of the changes of the configuration.

:ballot_box_with_check:	On the other hand, it is usually more flexible to run AutoRest locally to re-generate the code, and only check-in the final version of `readme.java.md`.
Following is the guide for running AutoRest locally.

If you have not installed the AutoRest, please see [[Working with AutoRest]] for the installation of `autorest` CLI.
It requires the installation of Node.js 12 or above.

As an example,
`autorest --version=3.8.1 --use=@autorest/java@4.0.57 --java --java-sdks-folder=<java-sdk-root> <readme>`

:ballot_box_with_check:	It is advised to use the latest version of `@autorest/java` extension (see [AutoRest.Java Release](https://github.com/Azure/autorest.java/releases)).

:warning: If your AutoRest configuration is in SDK repository, usually it is in folder `sdk/<service>/<module>/swagger`, named as `readme.md`, `readme_spec.md` or `readme.java.md`.

# Build

See [[Building]] and [[Adding a Module]].

Here is the list of files that you are required to modify/confirm for your new module.
- `eng/versioning/version_client.txt` for versioning
- `sdk/<service>/pom.xml` for project
- `sdk/<service>/ci.yml` for CI

The sdk-automation or Python script automatically created/modified these files for you. However it is still advised that you double check them.

# Install for Local Test

See [[Building]].
Install SDK to local maven repository:
`mvn install -f sdk/<service>/<module>/pom.xml -Dgpg.skip -Drevapi.skip -DskipTests`

Tips: Javadoc might fail if other than Java 11. If you see error message like "Error while generating Javadoc", you can add option `-Dmaven.javadoc.skip` to skip Javadoc.

See [Maven Getting Start Guide](https://maven.apache.org/guides/getting-started/index.html), if you would like to create a client that uses your SDK.
See `sdk/<service>/<module>/README.md` for adding the SDK to dependency.

# Improve SDK documentation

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

# Improve SDK code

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
4. "Browse" and upload `sdk/<service>/<module>/target/<module>-<version>-sources.jar`.

# Package Release

See [Release Checklist](https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/8/Release-Checklist?anchor=prepare-release-script).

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

Live tests requires one more environment variable:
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
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.776 s - in com.azure.messaging.webpubsubnew.ClientTests
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

An example of adding live tests is demonstrated in this [commit](https://github.com/Azure/azure-sdk-for-java/pull/27647/commits/8471797165c804a9e5601e61ba3e33783c94ae31).

### Record/playback tests

The live tests only runs when environment variable `AZURE_TEST_MODE` is set to `LIVE`, and hence it is usually run manually.

If you are making lots of customization to the SDK, and wish these tests to run every time during continuous integration when you modify code, you can consider changing them to record/playback tests.

#### Record

Firstly, the tests need to be recorded.

Remove `@DoNotRecord(skipInPlayback = true)` annotation in `ClientTests.java`.
And set environment variable `AZURE_TEST_MODE` to `RECORD`:
```
export AZURE_TEST_MODE=RECORD
```

Then call `mvn test` as if this is live tests.
Different from live tests, a folder `sdk/<service>/<module>/target/test-classes/session-records/` is created with the recorded request/response of the REST APIs.
Copy the folder to `sdk/<service>/<module>/src/test/resources/session-records/` and commit it to the SDK repository.

#### Playback

After `session-records` folder added to SDK repository, these recorded tests can now be run in playback mode automatically (it can be run locally via the same `mvn test` call, by setting environment variable `AZURE_TEST_MODE` to `PLAYBACK`).

Be aware that in playback mode during continuous integration, there is no test environment nor environment variables available. Hence if you rely on `Configuration.getGlobalConfiguration().get("<env_variable>")`, make sure you provide a second parameter as the default value, for the case when `<env_variable>` is not available.

An example of adding record/playback tests is demonstrated in this [commit](https://github.com/Azure/azure-sdk-for-java/pull/27647/commits/d0990781a6abc7c3dbf10cd2ca759dfc12c8180d).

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

You can add new class variables and new class methods to these classes, and with `partial-update` option in `swagger/README_SPEC.md`, new code generated via AutoRest will not override your change.

For modifying the signature or the implementation of a class method, please remove the `@Generated` annotation, so AutoRest.Java can recognize that you have modified the method.

If you would like to remove a class method, simply make the method package private, so it is not exposed to customer. Also you need to remove the `@Generated` annotation.

It is advised that you keep the modifications simple.
If certain feature requires complicated code, it is better to put the implementation code in some other classes within `implementation` package, and only add the public class method and invocation in these `Client` or `ClientBuilder` classes.