# Generate SDK

### Use Python script for first-time code generation

A [Python script](https://github.com/Azure/azure-sdk-for-java/blob/main/eng/mgmt/automation/generate_data.py) in Azure SDK for Java can help generate a minimal client (low-level client) SDK from OpenAPI specs.

Please see [[Working with AutoRest]] for the installation of `autorest` CLI. It also requires the installation of Node.js 10 or above, Java 8 or above, and Python 3.

Required options from user:
- `input-file`: URL to OpenAPI 2.0 specification JSON as input file.
- `group`: Group name under sdk/, sample: `storage`.
- `module`: Module name under sdk/<group>/, sample: `azure-storage-blob`.
- `credential-types`: Credential types, sample: `tokencredential` for AAD credential for OAuth 2.0 authentication.
- `credential-scopes`: OAuth 2.0 scopes, required if `credential-types` includes `tokencredential`.

As an example,

```
python eng/mgmt/automation/generate_data.py --input-file=https://github.com/Azure/azure-rest-api-specs/blob/main/specification/purview/data-plane/Azure.Analytics.Purview.Account/preview/2019-11-01-preview/account.json --group=purview --module=azure-analytics-purview-account --credential-types=tokencredential --credential-scopes=https://purview.azure.net/.default
```

This will generate the SDK under `sdk/purview/azure-analytics-purview-account`. And your follow-up work will mostly happen in this SDK folder.

### Follow-up code generation

A configuration file is generated at `swagger/README_SPEC.md` during first-time code generation. You can now edit it, and generate code through this configuration file.

E.g. `autorest --use=@autorest/java@4.0.40 swagger/README_SPEC.md`

It is advised to use the latest version of `autorest/java` extension (see [AutoRest Java Release](https://github.com/Azure/autorest.java/releases)).

# Build

See [[Building]] and [[Adding a Module]].

The actual configuration of the maven project would likely require modifying the aggregated `sdk/<group>/pom.xml` by adding your new `sdk/<group>/<module>` to it (and even `pom.xml` at root, if this is a new group).

And configuration of the CI/release pipeline would likely require modifying `sdk/<group>/ci.yml` by adding your artifact to it.

# Improve SDK documentation

There is many information about the SDK that AutoRest will never know. These can only be provided by a contributor.

### README

A minimal `README.md` is written by AutoRest. Your first task will be improving it.

You might want to modify `[product_documentation]` to point to your service documentation.

### Samples

A blank Java sample file is generated as `ReadmeSamples.java`, which is synchronized with your README (see [[JavaDoc with CodeSnippet]]).

A collection of generated Java sample files (based on `x-ms-examples` in OpenAPI specs) is generated under `<module>.generated` package. They might not be directly usable as runnable sample codes, however you should get the basic idea on how code works, and may even modify some to be runnable.

### Tests

A blank Java test file is generated as `ClientTests.java`, with set-up code that prepares the environment for test record and playback. You can follow-up with runnable test codes.

# Improve SDK code

`ClientBuilder`, `Client`, `AsyncClient` is likely the user-facing API surface that you might be interested to improve.

In `Client` and `AsyncClient`, generated methods are annotated with `@Generated`. If you want to modify these methods, do remove the annotation when doing so. You can add new methods.

The feature of merging generated code and your hand-written code in `Client` and `AsyncClient` is still under development.