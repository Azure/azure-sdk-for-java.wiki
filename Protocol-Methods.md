# Java Protocol Methods

Our protocols methods provide simple, reliable connections to APIs for previews and advanced usage.

Here's how to get started

pom.xml
```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core</artifactId>
  <version>1.16.0</version>
</dependency>
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core-experimental</artifactId>
  <version>1.0.0-beta.13</version>
</dependency>
```


Application.java
```java
ExampleClient client = new ExampleClientBuilder()
    .endpoint("https://example.org/")
    .credential(new DefaultAzureCredentialBuilder().build())
    .buildClient();

Response<ResponseContent> response = client.getHelloWithResponse(/*RequestOptions*/null, Context.NONE);

if (response.getStatusCode() != 200) {
    System.out.println("Failed with message " + response.getBody().toString());
} else {
    System.out.println("Succeeded with message " + response.getBody().toString());
}
```

## Code Snippets

**Code snippets for how to use our protocol methods**:

1. [Sample using JSON-P](#sample-using-json-p)
2. [Sample using Jackson](#sample-using-jackson)

## What is a protocol method

Our protocol methods provide simple, reliable connection to raw HTTP for previews and advanced usage. We provide caller `send_request` on the client to send requests to the service.
Calls through this method fully harness the power of `azure-core` and [`azure-identity`][azure_identity_docs]. We provide both synchronous and asynchronous protocol methods.

The basic structure of calls with protocol methods is:

1. [Initialize your client](#1-initialize-your-client "Initialize Your Client")
2. [Send the request](#2-send-the-request "Send the Request")
3. [Handle the response](#3-handle-the-response "Handle the Response")

We will go into each step in the following sections

## 1. Initialize Your Client

Protocol methods are accessed from the same client where high level methods are. The client can be created from a builder named `{ServiceName}Builder`. There is one builder in one library that can be used to create all the low level clients.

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
    .buildClient();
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

All client methods in the low level client will list all the required path, query, header, body parameters, and a `RequestOptions` parameter in the parameter list for the specific service method call. The `RequestOptions` parameter allows users to manipulate all aspects of the requests, before it is ultimately sent to the appropriate Azure endpoint.

The return type will be of `Response<ResponseContent>` for sync APIs and `Mono<Response<ResponseContent>`> for async APIs.

```java
Response<ResponseContent> methodCallWithResponse(String param1, String param2, RequestContent body, RequestOptions options, Context context);
```

```java
Mono<Response<ResponseContent>> methodCallWithResponse(String param1, String param2, RequestContent body, RequestOptions options);
```

### `RequestOptions`

The `RequestOptions` object allows customizing the HTTP request before the it's sent out. Most aspects of the request can be customized here, including URL, HTTP method, path parameters, query parameters, header parameters, and the request context.

When an API method from the Swagger spec is called, the URL, HTTP method, and the required parameters will be populated during the method call. Only the optional parameters should be specified as needed in `RequestOptions`, before the request is handed off to the `HttpPipeline` to be sent.

```java
package com.azure.core.http;

public class RequestOptions {
    public RequestOptions() { }

    public RequestOptions addQueryParam(String parameterName, String value);
    public RequestOptions addHeader(String header, String value);
    public RequestOptions addRequestCallback(Consumer<HttpRequest> requestCallback);
}
```

### Request body

The request body will be provided in type `RequestContent`. Users can choose the to use `byte[]`, `String` or `Flux<ByteBuffer>` to populate the request content. 

(This is currently being developed at https://github.com/Azure/azure-sdk-for-java/pull/21320)

### Optional query & header parameters

The optional query & header parameters can be specified on the `RequestOptions`.

```java
RequestOptions options = new RequestOptions()
    .addQueryParam("skipEncoding", "true")
    .addHeader("x-ms-header", "foo");
client.invokeWithResponse(options, Context.NONE); // Response<ResponseContent>
```

### Request URL & HTTP method

The request URL and HTTP method are settable on `RequestOptions` as a request callback:

```java
RequestOptions options = new RequestOptions()
    .addRequestCallback(request -> {
        request.setHttpMethod(HttpMethod.POST);
    })
client.invokeWithResponse(options, Context.NONE); // Response<ResponseContent>
```

Users can also call the "catch-all" `invokeWithResponse()` method on the client to send an arbitrary request with the current http pipeline:

```java
public Response<ResponseContent> invokeWithResponse(String url, HttpMethod httpMethod, BinaryData body, RequestOptions options, Context context);
```

## 3. Handle the Response

### `ResponseContent`
The protocol methods will return type `Response<ResponseContent>` where `ResponseContent` stores the response body. You can then convert the response body to the type you like.

(This is still being designed & developed in azure-core)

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

String response = client.entitesLinkingWithResponse(RequestContent.create(requestBody.toString()), null)
    .getBodyAsString();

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

<!-- LINKS -->

[azure_identity_docs]: https://docs.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable
[aad_authentication]: https://docs.microsoft.com/azure/cognitive-services/authentication?tabs=powershell#authenticate-with-an-authentication-token
[identity_credentials]: https://github.com/Azure/azure-sdk-for-java/tree/master/sdk/identity/azure-identity#credentials
[default_azure_credential]: https://docs.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable#authenticating-with-defaultazurecredential
[azure_key_credential]: https://docs.microsoft.com/en-us/java/api/com.azure.core.credential.azurekeycredential?view=azure-java-stable
[code_of_conduct]: https://opensource.microsoft.com/codeofconduct/
[coc_faq]: https://opensource.microsoft.com/codeofconduct/faq/
[coc_contact]: mailto:opencode@microsoft.com
