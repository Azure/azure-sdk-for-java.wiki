

# 1. Which Version of Spring Cloud Azure Should I Use?

Table 1: Mapping from Spring Boot / Spring Cloud version to Spring Cloud Azure version

| Spring Boot version   | Spring Cloud version   | Spring Cloud Azure version   |
|-----------------------|------------------------|------------------------------|
| 2.6.x                 | 2021.0.x               | 4.0.0                        |
| 2.5.x                 | 2020.0.x               | 4.0.0                        |
| 2.4.x                 | 2020.0.x               | 3.14.0                       |

NOTE: Spring Cloud Azure 3.x.x have all reached end of life status and are no longer supported.

## 1.1. I'm using Spring Boot version x
If you are using Spring Boot in your project, you can find related Spring Cloud Azure version from above table. For example: if you are using Spring Boot 2.6.x, you should use Spring Cloud Azure 4.0.0.

## 1.2. I'm using Spring Cloud version y
If you are using Spring Cloud in your project, you can also find related Spring Cloud Azure version from above table. For example, if you are using Spring Cloud 2021.0.x, you should use Spring Cloud Azure 4.0.0.

# 2. How to use this version in my project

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

```
dependencyManagement {
  imports {
    mavenBom "com.azure.spring:spring-cloud-azure-dependencies:4.0.0"
  }
}
```

# 3. If Your Spring Boot Version Can Not Found in Above Table
If your Spring Boot version can not found in above table, then you can not use Spring Cloud Azure.
If you want to use Spring Cloud Azure, please upgrade the version of Spring Boot.

# 4. If you are using Spring Cloud Azure 3.x.x
Spring Cloud Azure 3.x.x have all reached end of life status and are no longer supported. Please refer to [Migration Guide for 4.0](https://microsoft.github.io/spring-cloud-azure/4.0.0/reference/html/appendix.html#migration-guide-for-4-0) to migrate to 4.0.
