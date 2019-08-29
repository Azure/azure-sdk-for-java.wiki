## Default HTTP Client
By default all client libraries ship without any baked-in HTTP client. Users who want to use a client library are encouraged to opt-in to the relevant HTTP client for their needs. For most situations, this is achieved by including the following dependency in the Maven pom.xml file:

```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core-http-netty</artifactId>
</dependency>
```

This will automatically configure all client libraries on the same classpath to make use of Netty for the HTTP client.

If, instead of Netty it is preferable to use OkHTTP, there is a HTTP client available for that too. Simply include the following dependency instead:

```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core-http-okhttp</artifactId>
</dependency>
```

## Configuring HTTP Clients
When an HTTP client is included on the classpath, as shown above, it is not necessary to specify it in the client library [builders](Creating-Service-Clients), unless you want to customize the HTTP client in some fashion. If this is desired, the `httpClient` builder method is often available to achieve just this, by allowing users to provide a custom (or customized) `com.azure.core.http.HttpClient` instances.

For starters, by having the Netty or OkHTTP dependencies on your classpath, as shown above, you can create new instances of these `HttpClient` types using their builder APIs. For example, here is how you would create a Netty HttpClient instance:

```java
HttpClient client = new NettyAsyncHttpClientBuilder()
    .port(8080)
    .wiretap(true)
    .build();
```

Creating an instance like this is not useful on its own. It is best to fluently build this alongside the appropriate service client. For example, this could be combined into the [Azure App Configuration](https://github.com/Azure/azure-sdk-for-java/tree/master/sdk/appconfiguration/azure-data-appconfiguration) client builder in a fluent manner, as such:

```java
ConfigurationClient configurationClient = new ConfigurationClientBuilder()
    .httpClient(new NettyAsyncHttpClientBuilder()
        .port(8080)
        .wiretap(true)
        .build())
    .endpoint("https://myconfig.azure.net/")
    .credential(new ConfigurationClientCredentials(connectionString))
    .buildClient();
```

The API that is offered on the `NettyAsyncHttpClientBuilder` is Netty-specific, and similarly, the `OkHttpAsyncHttpClientBuilder` has OkHttp-specific APIs.

## Writing a Custom HTTP Client Plugin
There is also support for writing a custom HTTP client plugin, and then using this throughout the Azure Java client libraries. This is explained in more detail in the [HTTP clients extension points](Custom-HTTP-clients) documentation.