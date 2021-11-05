### Use Python script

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

This will generate the SDK under `sdk/purview/azure-analytics-purview-account`.
