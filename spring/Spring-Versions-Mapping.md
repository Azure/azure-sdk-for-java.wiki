
# Which Version of Spring Cloud Azure Should I Use

Table 1: Mapping from Spring Boot / Spring Cloud version to Spring Cloud Azure version

| Spring Boot version   | Spring Cloud version   | Spring Cloud Azure version                                                                                                                                                                                            |
|-----------------------|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2.6.x                 | 2021.0.x               | [![Maven Central](https://img.shields.io/maven-central/v/com.azure.spring/spring-cloud-azure-autoconfigure/4.0.0.svg)](https://search.maven.org/artifact/com.azure.spring/spring-cloud-azure-autoconfigure/4.0.0/jar) |
| 2.5.x                 | 2020.0.x               | [![Maven Central](https://img.shields.io/maven-central/v/com.azure.spring/spring-cloud-azure-autoconfigure/4.0.0.svg)](https://search.maven.org/artifact/com.azure.spring/spring-cloud-azure-autoconfigure/4.0.0/jar) |
| 2.4.x                 | 2020.0.x               | [![Maven Central](https://img.shields.io/maven-central/v/com.azure.spring/azure-spring-boot/3.14.0.svg)](https://search.maven.org/artifact/com.azure.spring/azure-spring-boot/3.14.0/jar)                             |

**NOTE**: Spring Cloud Azure 3.x.x have all reached end of life status and are no longer supported. Please upgrade to 4.0.0. You can refer to [Migration Guide for 4.0](https://microsoft.github.io/spring-cloud-azure/4.0.0/reference/html/appendix.html#migration-guide-for-4-0) to migrate to 4.0.

## I'm Using Spring Boot Version X
If you are using Spring Boot in your project, you can find related Spring Cloud Azure version from above table. For example: if you are using Spring Boot 2.6.x, you should use Spring Cloud Azure 4.0.0.

## I'm Using Spring Cloud Version Y
If you are using Spring Cloud in your project, you can also find related Spring Cloud Azure version from above table. For example, if you are using Spring Cloud 2021.0.x, you should use Spring Cloud Azure 4.0.0.

# How To Use This Version in My Project

Now that you know which version to use, you can add the Spring Cloud Azure BOM to your application.

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-dependencies</artifactId>
      <version>4.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

You can refer to [Reference Doc](https://microsoft.github.io/spring-cloud-azure/4.0.0/reference/html/index.html#setting-up-dependencies) to get more information about setting up dependencies.

# If My Spring Boot Version Can Not Found in Above Table
If your Spring Boot version can not found in above table, you can upgrade your Spring Boot version, or asking help by creating a new issue in [azure-sdk-for-java repo](https://github.com/Azure/azure-sdk-for-java/issues).

# If I'm Using Spring Cloud Azure 3.x.x
Spring Cloud Azure 3.x.x have reached end of life status and are no longer supported. 

 - It's suggested to upgrade to 4.0. Please refer to [Migration Guide for 4.0](https://microsoft.github.io/spring-cloud-azure/4.0.0/reference/html/appendix.html#migration-guide-for-4-0) to get more information about how to do migration.
 - If you still want to use 3.x.x, please import bom like this:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-boot-bom</artifactId>
      <version>3.14.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-cloud-dependencies</artifactId>
      <version>2.14.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```
