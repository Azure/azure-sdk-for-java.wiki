# Introduction

The Azure client libraries for Java offer a consistent and robust [logging story](https://github.com/Azure/azure-sdk-for-java/wiki/Logging-with-Azure-SDK) to enable
client side troubleshooting. But, the client libraries make network calls, over various protocols, which may lead to troubleshooting scenarios that extend outside of
the troubleshooting scope provided. When this happens external tooling to diagnos networking issues is the solution. We'll discuss a few applications that are able to
diagnos networking issues of various complexity. The scenarios will range from troubleshooting an unexpected response value from a service to root causing a connection
closed exception.

## Fiddler

Fiddler is an HTTP debugging proxy that allows for requests and responses passed through it to be logged as-is. Capturing the raw requests ans responses helps aid in
troubleshooting scenarios where the service gets an unexpected request or the client receives an unexpected response. To use Fiddler the client library will need to
be configured with an HTTP proxy. If HTTPS is being used additional configuration will be needed if the decrypted request and response bodies need to be inspected.

### Adding an HTTP proxy

The Azure HTTP library implementations, `azure-core-http-netty` and `azure-core-http-okhttp`, offer multiple ways to configure a proxy.

#### Environment configuration

By default, when the HTTP client builder isn't passed `Configuration.NONE`, and no proxy has been configured it will inspect the environment for the following
(in order):

- `HTTPS_PROXY`
- `HTTP_PROXY`
- `https.proxy*`
- `http.proxy*`

If the environment is configured with one of the configurations above it will be loaded and used as the proxy for the `HttpClient`.

**_Example_**

This example sets the default Fiddler proxy with `HTTP_PROXY`.

```bash
java -DHTTP_PROXY="http://localhost:8888" -jar example.jar
```

When the default HTTP client builder is used it will scan the environment for proxy configurations and find `HTTP_PROXY=http://localhost:8888` and use it as
the proxy for the constructed `HttpClient`.

#### Using a Configuration object

For finer grain reusable configuration a `Configuration` object with one of the above environment configurations can be passed into the HTTP client builder to
implicitly configure the proxy for the `HttpClient`.

**_Example_**

This example creates a new `Configuration` that sets the default Fiddler proxy with `java.net.httpProxy` configurations.

```java
Configuration configuration = new Configuration()
    .put("java.net.useSystemProxies", "true")
    .put("http.proxyHost", "localhost")
    .put("http.proxyPort", "8888");

HttpClient nettyHttpClient = new NettyAsyncHttpClientBuilder()
    .configuration(configuration)
    .build();

HttpClient okHttpHttpClient = new OkHttpAsyncHttpClientBuilder()
    .configuration(configuration)
    .build();
```

`java.net.http*` is split across multiple environment configurations and has a prerequisite configuration to signal that they are allowed to be used. The
HTTP client builder needs to have the constructed `Configuration` passed, otherwise it will use the global environment configuration scope. This scoping allows
for configurations that can be shared but don't affect the entire application.

#### HTTP client builder

Configuring the HTTP client builder with `ProxyOptions` is the most granular way to configure a proxy. This method isn't shareable across multiple locations
but offers the best scoping possible.

**_Example_**

This example sets the proxy using `ProxyOptions`.

```java
HttpClient nettyHttpClient = new NettyAsyncHttpClientBuilder()
    .proxy(new ProxyOptions(ProxyOptions.HTTP, new InetSocketAddress("localhost", 8888)))
    .build();

HttpClient okHttpHttpClient = new OkHttpAsyncHttpClientBuilder()
    .proxy(new ProxyOptions(ProxyOptions.HTTP, new InetSocketAddress("localhost", 8888)))
    .build();
```

### Enable HTTPS decryption

## Wireshark

### Install Wireshark

## tcpdump
