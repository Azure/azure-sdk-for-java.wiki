# Client configuration

## .Configure()

Other than calling `Azure.authenticate()` directly, you can also call `Azure.configure()` to configure the client before calling `.authenticate()`.

Note that instances of `Azure` and `Azure.Authenticated` are immutable. No configurations can be applied after `.authenticate()` is called.

The available configurations are:

- `withLogLevel()` set the level of HTTP logging
- `withInterceptor()` append an interceptor to the HTTP pipeline
- `withUserAgent()` set the `User-Agent` header value
- `withReadTimeout()` set the read timeout from socket. Default is 30 seconds.
- `withConnectionTimeout()` set the connection timeout. Default is 10 seconds.
- `withMaxIdleConnections()` set the max idle connections. Default is 5.
- `withCallbackExecutor()` set the executor to run asynchronous callbacks
- `withProxy()` set the proxy to use

## RestClient
Another overload of `.authenticate()` takes a `RestClient` as a parameter. This is a pre-configured client that handles all the configurations plus authentication.
On a `RestClient.Builder`, You have all the configurations listed above, plus
1. specifying the base URL
2. adding a credential

Both are required to construct a functional `RestClient`.

## OkHttpClient.Builder & Retrofit.Builder
Azure SDK for Java leverages OkHttp and Retrofit behind the scene. You can pass your own pre-configured builders for them to the `RestClient.Builder` contructor.