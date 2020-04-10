## Introduction

Azure Core offers the `ProxyOptions` model to configure proxies in an `HttpClient` in a consistent manner. Each `HttpClient` builder maintained by the SDK team has an API for `ProxyOptions`, when an `HttpClient` is built it will use the options to configured its proxy.

### Configuring a proxy

`ProxyOptions` requires the network protocol and the proxy address, additionally authentication credentials and non proxying hosts can be added.

#### Simple ProxyOptions

In this scenario we are forwarding our requests through Fiddler to investigate a malformed response.

```java
ProxyOptions proxyOptions = new ProxyOptions(ProxyOptions.Type.HTTP, new InetSocketAddress("http://localhost", 8888);
```

#### Advanced ProxyOptions

After attempting to use the simple `ProxyOptions` we learned that Fiddler is requiring Basic proxy authorization (username: 1, password: 1)
and learned that requests going to Azure Storage Blobs aren't the source of the issue. We'll add authentication support and set Azure Storage
URLs as non proxying hosts.

```java
ProxyOptions proxyOptions = new ProxyOptions(ProxyOptions.Type.HTTP, new InetSocketAddress("http://localhost", 8888)
    .setCredentials("1", "1")
    .setNonProxyHosts("https://*.blob.core.windows.net");
```

### Environment proxy

### Proxy authentication