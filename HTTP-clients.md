## Introduction
Azure Core offers the `HttpClient` interface as a standard way to send and receive HTTP requests and responses. There is no implementation built into Azure Core, instead a service provider interface (SPI) is used to retrieve an available implementation from the classpath. The SPI allows for the networking layer to be plug-able and removes a dependency on a given implementation.

### Implementations
Two `HttpClient` implementations are released and maintained by the SDK team, these are based on the commonly used Netty and OkHttp libraries.

By default all HTTP based SDKs add the Netty implementation as a dependency, this removes the requirement for an additional dependency to be listed in projects consuming these SDKs.

### Replacing the Default HTTP Client
The dependency on the Netty implementation is removable if another implementation is preferred, such as the OkHttp implementation. This is done by excluding the Netty dependency in your pom.xml and including the other implementation as a dependency, the following is an example using `azure-security-keyvault-secrets`.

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

**NOTE**: If the Netty dependency is removed but no implementation is given in its place the application will fail to start. An `HttpClient` implementation must exist on the classpath.

## Configuring HTTP Clients
When building a service client it will default to using `HttpClient.createDefault()`, this returns a basic `HttpClient` based on the implementation loaded by the SPI. If a more complex `HttpClient` is required, such as requiring a proxy, each implementation offers a builder that allows for a configured `HttpClient` to be constructed, these are `NettyAsyncHttpClientBuilder` and `OkHttpAsyncHttpClientBuilder`. These builders will share a common set of configurations such as proxying and communication port but will contain configurations that are specific to each implementation.

### Example

The following examples show how to build an `HttpClient` that proxies through `http://localhost:3128` and authenticates with user `example` whose password is `weakPassword`.

#### Netty

```java
HttpClient httpClient = new NettyAsyncHttpClientBuilder()
    .proxy(new ProxyOptions(ProxyOptions.Type.HTTP, new InetSocketAddress("localhost", 3128))
        .setCredentials("example", "weakPassword"))
    .build();
```

#### OkHttp

```java
HttpClient httpClient = new OkHttpAsyncHttpClientBuilder()
    .proxy(new ProxyOptions(ProxyOptions.Type.HTTP, new InetSocketAddress("localhost", 3128))
        .setCredentials("example", "weakPassword"))
    .build();
```

The constructed `HttpClient` can now be passed into a service client builder to be used as the client it uses to communicate to the service. The following example is using it to build a Azure Storage Blob client.

```java
BlobClient blobClient = new BlobClientBuilder()
    .connectionString(<connection string>)
    .containerName("container")
    .blobName("blob")
    .httpClient(httpClient)
    .build();
```

## Writing a Custom HTTP Client Plugin
There is also support for writing a custom HTTP client plugin, and then using this throughout the Azure Java client libraries. This is explained in more detail in the [HTTP clients extension points](Custom-HTTP-clients) documentation.