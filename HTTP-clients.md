## Replacing the Default HTTP Client
All client libraries, by default, use the Netty HTTP client, and there is no additional dependencies required to include this client. If, instead of Netty it is preferable to use OkHTTP, there is a HTTP client available for that too. To use this, exclude the default Netty HTTP client, and include OkHTTP client in your pom.xml. For example, if you are using `azure-security-keyvault-secrets`, your Maven pom would be updated to the following:

[//]: # ({x-version-update-start;com.azure:azure-security-keyvault-secrets;current})
```xml
<dependency>
    <groupId>com.azure</groupId>
    <artifactId>azure-security-keyvault-secrets</artifactId>
    <version>4.1.0</version>
    <exclusions>
      <exclusion>
        <groupId>com.azure</groupId>
        <artifactId>azure-core-http-netty</artifactId>
      </exclusion>
    </exclusions>
</dependency>
```
[//]: # ({x-version-update-end})
[//]: # ({x-version-update-start;com.azure:azure-core-http-okhttp;current})
```xml
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-core-http-okhttp</artifactId>
  <version>1.1.0</version>
</dependency>
```
[//]: # ({x-version-update-end})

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