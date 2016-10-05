# Up and Running

## Requirements
- Java 7+
- Android 2.3+

## Maven dependency
```xml
<dependency>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure</artifactId>
    <version>1.0.0-beta3</version>
</dependency>
```

## First line of code
Open your favorite IDE, and type
```java
Azure azure = Azure.
```
you will be prompted with a few `authenticate(...)` overloads. Refer to [this tutorial](https://github.com/Azure/azure-sdk-for-java/blob/master/AUTH.md) to create an authentication file in 8 steps. And pass it to
```java
Azure azure = Azure.authenticate(new File("my.azureauth")).withDefaultSubscription();
```
Now you have complete access to your subscription in Azure.

Note that the Azure SDK is best used with an IDE.