# Java Low Level Client

Our low-level clients provide simple, reliable connections to APIs for previews and advanced usage.

Here's how to get started

pom.xml
```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core</artifactId>
  <version>1.15.0</version>
</dependency>
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core-experimental</artifactId>
  <version>1.0.0-beta.12</version>
</dependency>
```


Application.java
```java
ExampleClient client = new ExampleClientBuilder()
    .endpoint("https://example.org/")
    .credential(new DefaultAzureCredentialBuilder().build())
    .build();

DynamicRequest request = client.getHello();
DynamicResponse response = request.send();

if (response.getStatusCode() != 200) {
    System.out.println("Failed with message " + response.getBody().toString());
} else {
    System.out.println("Succeeded with message " + response.getBody().toString());
}
```

## Code Snippets

**Code snippets for how to use our Low-Level clients**:

1. [Sample using JSON-P](#sample-using-json-p)
2. [Sample using Jackson](#sample-using-jackson)

## What is a Low-Level Client

Our low-level clients provide simple, reliable connection to raw HTTP for previews and advanced usage. We provide caller `send_request` on the client to send requests to the service.
Calls through this method fully harness the power of `azure-core` and [`azure-identity`][azure_identity_docs]. We provide both synchronous and asynchronous low-level clients.

The basic structure of calls with low-level clients is:

1. [Initialize your client](#1-initialize-your-client "Initialize Your Client")
2. [Send the request](#2-send-the-request "Send the Request")
3. [Handle the response](#3-handle-the-response "Handle the Response")

We will go into each step in the following sections

## 1. Initialize Your Client

Low level clients can be created from a builder named `{ServiceName}Builder`. There is one builder in one library that can be used to create all the low level clients.

Most clients require authenticating through their `credential` parameter. Depending on what authentication support your library is using, you can either [authenticate-with-aad](#authenticating-with-aad) or [authenticate with an `AzureKeyCredential`](#authenticating-with-azurekeycredential).

Additionally, most of our clients accept an `endpoint` parameter at initialization, usually a link to your own resource.

### Authenticating with AAD

Depending on your library, our clients support authenticating with an [Azure Active Directory (AAD) token credential][aad_authentication]. We always recommend using a [credential type][identity_credentials] obtained from the [`azure-identity`][azure_identity_docs] library for AAD authentication. For this example,
we use the most common [`DefaultAzureCredential`][default_azure_credential].

As an installation note, the [`azure-identity`][azure_identity_docs] library is not a dependency of this library. Please add `com.azure:azure-identity` to your `pom.xml` before using [AAD authentication][aad_authentication]:

```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-identity</artifactId>
  <version>1.2.5</version>
</dependency>
```

The following code snippet shows you how to authenticate with a [`DefaultAzureCredential`][default_azure_credential].

```java
ExampleClient client = new ExampleClientBuilder()
    .endpoint("https://example.org/")
    .credential(new DefaultAzureCredentialBuilder().build())
    .build();
```

### Authenticating with [`AzureKeyCredential`][azure_key_credential]

Some libraries support authenticating with an [`AzureKeyCredential`][azure_key_credential]. The following code snippet shows you how to authenticate with an
[`AzureKeyCredential`][azure_key_credential]

```java
HttpPipelinePolicy authPolicy = new AzureKeyCredentialPolicy("key-name",
            new AzureKeyCredential("key-value"));

ExampleClient client = new ExampleClientBuilder()
    .endpoint("https://example.org/")
    .credential(new AzureKeyCredential("key"))
    .build();
```

## 2. Send a request

### `DynamicRequest`

All client methods in the low level client will list all the required path, query, and header parameters in the parameter list for the specific service method call. All method calls return immediately, having not yet performed any server queries. The return type will be of `DynamicRequest`, a new type added into `azure-core-experimental` specifically to enable low level clients. A `DynamicRequest` provides API to manipulate all aspects of the requests, before it is ultimately sent to the appropriate Azure endpoint:

```java
public DynamicRequest methodCall(String param1, String param2);
```

The `DynamicRequest` object is the intermediate state after a method call is invoked, before the actual request is sent. All aspects of the request can be customized here, including request body, URL, HTTP method, path parameters, query parameters, header parameters, and the request context.

When an API method from the Swagger spec is called, the URL, HTTP method, and path parameters will be populated during the method call. Only the request body should be specified as needed, before the user can call the `send()` or `sendAsync()` method on the `DynamicRequest` object to get a `DynamicResponse`.

```java
package com.azure.core.experimental.http;

public class DynamicRequest {
    public DynamicRequest(HttpPipeline httpPipeline) { }

    public HttpPipeline getHttpPipeline();
    public Context getContext();

    public DynamicRequest setUrl(String url);
    public DynamicRequest setHttpMethod(HttpMethod httpMethod);
    public DynamicRequest setPathParam(String parameterName, String value);
    public DynamicRequest addQueryParam(String parameterName, String value);
    public DynamicRequest addHeader(String header, String value);
    public DynamicRequest addHeader(HttpHeader httpHeader);
    public DynamicRequest setHeaders(HttpHeaders HttpHeaders);
    public DynamicRequest setBody(String body);
    public DynamicRequest setBody(Object body);
    public DynamicRequest setBody(BinaryData body);
    public DynamicRequest setContext(Context context);
    public DynamicResponse send();
    public Mono<DynamicResponse> sendAsync();
}
```

### Request body

The request body can be provided as type `String`. Users can choose the serializer of their preference to build this string. Samples of popular serializers will be provided. There are couple of them in the [Samples](#samples) section.

The request body can also be provided as an arbitrary type. It will be serialized using the `ObjectSerializer` specified by the user on the client builder.

Finally, `BinaryData` may be employed as a data interchange tool to accept data, and from which it will be serialized appropriately based on the configuration of the `BinaryData` instance.

### Path & query parameters

The request path & query parameters will be of type `String`. They can be specified on the `DynamicRequest`.

```java
client.invoke() // DynamicRequest
    .setUrl("foo/{fooName}")
    .setHttpMethod("POST")
    .setPathParam("fooName", "myFoo1")
    .setQueryParam("skipEncoding", "true")
    .send(); // DynamicResponse
```

### Header parameters

The request header parameters will be of type `String`. They can be specified on the `DynamicRequest`.

```java
client.methodCall() // DynamicRequest
    .setHeader("x-ms-version", "2020-12-01")
    .send(); // DynamicResponse
```

### Request URL & HTTP method

The request URL and HTTP method are settable on `DynamicRequest` but are pre-populated on Swagger defined API methods. They must be provided if the user is calling the "catch-all" `invoke()` method on the client.


## 3. Handle the Response

### `DynamicResponse`
The LLC methods will return type `DynamicRequest`. Calling `send()` on `DynamicRequest` returns a `DynamicResponse` where you can get the response body as a `BinaryData`. The `BinaryData` is an existing utility in azure-core that can be converted into a `String`, an `InputStream`, or a model type to deserialize into.

```java
package com.azure.core.http;

public class DynamicResponse {
    DynamicResponse(HttpResponse response) { }

    public int getStatusCode();
    public HttpHeaders getHeaders();
    public HttpRequest getHttpRequest();
    public BinaryData getBody();
}
```

Calling `sendAsync()` on the `DynamicRequest` will return a `Mono<DynamicResponse>`, which is more applicable in fully asynchronous use cases.

### Headers

The headers will be accessible as strings on the azure-core type `DynamicResponse`.

## Examples

### Sample using JSON-P

This is an example of using [JSON-P](https://jsonp.java.net/) for constructing a request and parsing a response: 

```java
TextAnalyticsClient client = new TextAnalyticsClientBuilder()
        .credential(new AzureKeyCredential("{ApiKey}"))
        .endpoint("{Endpoint}")
        .httpClient(new NettyAsyncHttpClientBuilder().build())
        .buildClient();

JsonObject document = Json.createObjectBuilder()
        .add("id", "0")
        .add("text", "Old Faithful is a geyser at Yellowstone Park.")
        .build();

JsonObject batchInput = Json.createObjectBuilder()
        .add("documents", Json.createArrayBuilder().add(document).build())
        .build();

String response = client.getLinkedEntities().setBody(batchInput.toString()).send().getBody().toString();

JsonReader jsonReader = Json.createReader(new StringReader(response));
JsonObject result = jsonReader.readObject();

result.getJsonArray("entities").forEach(linkedEntity -> {
    JsonObject entity = linkedEntity.asJsonObject();
    System.out.println("Linked Entities:");
    System.out.printf("Name: %s, data source: %s, URL: %s, Bing Entity Search API ID: %s.%n",
            entity.getString("name"), entity.getString("dataSource"), entity.getString("url"), entity.getString("bingId"));
    entity.getJsonArray("matches").forEach(entityMatch -> {
        JsonObject match = entity.asJsonObject();
        System.out.printf("Matched entity: %s, confidence score: %f.%n",
                match.getString("text"), match.getJsonNumber("confidenceScore").doubleValue());
    });
});
```

### Sample using Jackson
```java
TextAnalyticsClient client = new TextAnalyticsClientBuilder()
        .credential(new AzureKeyCredential("{ApiKey}"))
        .endpoint("{Endpoint}")
        .httpClient(new NettyAsyncHttpClientBuilder().build())
        .buildClient();

ObjectMapper mapper = new ObjectMapper();

ObjectNode input = mapper.createObjectNode();
input.put("id", "0");
input.put("text", "Old Faithful is a geyser at Yellowstone Park.");
ArrayNode documents = mapper.createArrayNode();
documents.add(input);
ObjectNode batchInput = mapper.createObjectNode();
batchInput.set("documents", documents);
JsonNode result = mapper.readTree(client.getLinkedEntities().setBody(batchInput.toString()).send().getBody().toString());
JsonNode document = result.get("documents").get(0);

((ArrayNode) document.get("entities")).forEach(linkedEntity -> {
    System.out.println("Linked Entities:");
    System.out.printf("Name: %s, data source: %s, URL: %s, Bing Entity Search API ID: %s.%n",
            linkedEntity.get("name").asText(), linkedEntity.get("dataSource").asText(), linkedEntity.get("url").asText(), linkedEntity.get("bingId").asText());
    linkedEntity.get("matches").forEach(entityMatch -> System.out.printf("Matched entity: %s, confidence score: %f.%n",
            entityMatch.get("text").asText(), entityMatch.get("confidenceScore").asDouble()));
});
```


<!-- LINKS -->

[azure_identity_docs]: https://docs.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable
[aad_authentication]: https://docs.microsoft.com/azure/cognitive-services/authentication?tabs=powershell#authenticate-with-an-authentication-token
[identity_credentials]: https://github.com/Azure/azure-sdk-for-java/tree/master/sdk/identity/azure-identity#credentials
[default_azure_credential]: https://docs.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable#authenticating-with-defaultazurecredential
[azure_key_credential]: https://docs.microsoft.com/en-us/java/api/com.azure.core.credential.azurekeycredential?view=azure-java-stable
[code_of_conduct]: https://opensource.microsoft.com/codeofconduct/
[coc_faq]: https://opensource.microsoft.com/codeofconduct/faq/
[coc_contact]: mailto:opencode@microsoft.com
