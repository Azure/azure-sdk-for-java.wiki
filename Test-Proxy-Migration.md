## Test Proxy Server

It is common practice in many of our SDKs to test service client code by recording HTTP requests and
responses during a test run against a live endpoint and then playing back the
matching responses to requests in subsequent runs.

The basic idea is
to have a test server that sits between the client being tested and the live
endpoint. Instead of mocking out the communication with the server, the
communication can be redirected to a test server.

## Major benefits
1) Repo size - Our repos are getting big and the biggest contributor to this issue are recordings. Consolidating on a single solution and recording format makes it easier to have the storage for recordings moved outside of main repo.
2) Share Code - reusing/centralizing the general code for recording and playback. eg: test server is
hard-wired for sanitization/redirection defaults
3) Performance testing - eliminate server-side bottlenecks from
a benchmark so instead of contacting the live service, a test
service can respond with recorded/cached responses.

## Roll-out strategy
The roll-out strategy can be split into below phases:
1) [Re-recording test recordings with the test-proxy integration](#1-re-recording-test-recordings-with-the-test-proxy-integration)
2) [Migrating re-recorded recordings to assets repo](#2-migrating-re-recorded-recordings-to-assets-repo)
3) [Using test proxy going forward](#3-using-test-proxy-going-forward)

### 1) Re-recording test recordings with the test-proxy integration
Each SDK needs to re-record its test recordings using the test-proxy integration to ensure a consolidated recording format with serialized/sanitized requests and their matching responses.
#### Steps:
1) Run & update test recordings using the [test-proxy integration](https://github.com/Azure/azure-sdk-for-java/pull/32668).
2) Add [custom sanitizers](https://github.com/samvaity/azure-sdk-for-java/blob/ed6c25bd9521631080fbd0c2eeeac5180fac4fe4/sdk/formrecognizer/azure-ai-formrecognizer/src/test/java/com/azure/ai/formrecognizer/documentanalysis/administration/DocumentModelAdministrationClientTestBase.java#L52-L56) if needed to address service-specific redactions. [Default redactors](https://github.com/Azure/azure-sdk-for-java/blob/caf484edbb1b679243ffa960f7960ddf643362d6/sdk/core/azure-core-test/src/main/java/com/azure/core/test/utils/TestProxyUtils.java#L89-L96) are already set up here in Test Proxy for primary sanitization.
3) Check in the updated recordings to the main repo, [example recording](https://github.com/samvaity/azure-sdk-for-java/blob/ed6c25bd9521631080fbd0c2eeeac5180fac4fe4/sdk/formrecognizer/azure-ai-formrecognizer/src/test/resources/session-records/EXAMPLE_DocumentModelAdminClientTest.getModelWithResponse%5B1%5D.json)

### 2) Migrating re-recorded recordings to [assets repo](https://github.com/Azure/azure-sdk-assets/blob/main/README.md)
Migrating the test recordings to the asset repo will enable the test proxy to work against repositories and will not require them to emplace their test recordings directly alongside their test implementations.
#### Steps:
1) Create an `asset.json` file for each SDK i.e `sdk/tables/assets.json`.
The [asset.json](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#the-assetsjson-and-how-it-enables-external-recordings) file basically will allow the test-proxy to restore a set of recordings to a path, then load the recording from that newly gathered data.
2) Moving files from the main repo to the asset repo. 
This step will involve using the test proxy for actually [pushing](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#push) the recording assets over to the asset repo.
Once the recordings are pushed the respective SDK `asset.json` in the main repo also needs to be replaced with the `updated asset.json` holding the new `Tag` information.

### 3) Using test proxy going forward
Test-Proxy maintains a _separate clone_ for each assets.json. The recording files will be located under your repo root under the `.assets` folder.
```text
+-------------------------------+
|  azure-sdk-for-java/        |
|    sdk/                       |
|      storage/                 |
| +------assets.json            |
| |    appconfiguration/        |
| | +----assets.json            |
| | |  keyvault/                |
| | |    azure-keyvault-secrets |
| | |      assets.json-------+  |
| | |    azure-keyvault-keys |  |
| | |      assets.json---+   |  |
| | |                    |   |  |
| | |.assets/            |   |  |
| | +--AuN9me8zrT/       |   |  |
| |      <sparse clone>  |   |  |
| +----5hgHKwvMaN/       |   |  |
|        <sparse clone>  |   |  |
|      AuN9me8zrT--------+   |  |
|        <sparse clone>      |  |
|      BSdGcyN2XL------------+  |
|        <sparse clone>         |
+-------------------------------+
```

#### Local testing with test proxy (`Playback` mode)
When running tests in Playback mode, the `test-proxy` automatically checks out the appropriate tag in each local assets repo and peforms testing.

#### Running tests in `Record` mode
After running tests in record mode, the newly updated recordings will be available within the associated assets repository.
You can then, view the changes before [pushing the updated recordings](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#pushing-new-recordings) to the assets repo.
You can either use `CLI` or `Docker` commands to push the recordings.

CLI

`test-proxy push <path-to-assets-json>`

Docker

`docker run --rm -v "C:/repo/sdk-for-java:/srv/testproxy"  -e "GIT_TOKEN=myveryrealtoken" -e "GIT_COMMIT_OWNER=scbedd" -e  "GIT_COMMIT_EMAIL=scbedd@microsoft.com" azsdkengsys.azurecr.io/engsys/test-proxy:latest test-proxy push -a sdk/tables/assets.json`

## Test Proxy CLI commands.
The test proxy enables CLI interactions with the external assets repository using the `sdk/<sdk-name>/asset.json` file.

#### [Restore operation](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#restore)
To locally `clone` or `pull` assets/test-recording associated with a particular `asset.json` file.

`test-proxy restore --assets-json-path <assetsJsonPath>`

#### [Reset operation](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#reset)
To `reset` the local copy of the files back to the version targeted in the given assets.json file.

`test-proxy reset --assets-json-path <assetsJsonPath>`

#### [Push operation](https://github.com/Azure/azure-sdk-tools/tree/main/tools/test-proxy/documentation/asset-sync#push)
To `push` the updated/local assets to the assets repo.

`test-proxy push --assets-json-path <assetsJsonPath>`



For more details/doubts on test-proxy workings, follow [Teams channel](https://teams.microsoft.com/l/channel/19%3ab7c3eda7e0864d059721517174502bdb%40thread.skype/Test-Proxy%2520-%2520Questions%252C%2520Help%252C%2520and%2520Discussion?groupId=3e17dcb0-4257-4a30-b843-77f47f1d4121&tenantId=72f988bf-86f1-41af-91ab-2d7cd011db47)