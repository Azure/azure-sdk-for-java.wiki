## HTTP Client Implementations for Azure V2 Libraries

Azure SDK for Java V2 libraries support multiple HTTP client implementations. Depending on your Java version and requirements, you can choose one of the following:

### 1. JDK HttpClient
- **Description:** Built-in Java HTTP client, available from Java 12 onwards. 

### 2. Netty 
- **Description:** [Netty based](https://netty.io/wiki/user-guide-for-4.x.html) HTTP client implementation, available from Java 8 onwards. 
- **Dependency:**
    ```xml
    <dependency>
      <groupId>io.clientcore</groupId>
      <artifactId>http-netty4</artifactId>
      <version>LATEST</version>
    </dependency>
    ```
---

### 3. OkHttp
- **Description:** [OkHttp3 based](https://square.github.io/okhttp/) HTTP client implementation, available from Java 8 onwards. 
- **Dependency:**
    ```xml
    <dependency>
      <groupId>io.clientcore</groupId>
      <artifactId>http-okhttp3</artifactId>
      <version>LATEST</version>
    </dependency>
    ```
- See [instructions](https://github.com/Azure/azure-sdk-for-java/wiki/Add-OkHttp-dependency) to add this library as dependency.

### 4. Custom implementation
Refer to [this wiki](https://github.com/Azure/azure-sdk-for-java/wiki/Custom-HTTP-Clients) to implement a custom HTTP client