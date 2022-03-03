
## Spring Cloud Azure support policy

**Spring Cloud Azure** support policy is same to [Spring Boot OSS support policy](https://spring.io/projects/spring-boot#support). Current supported versions are 2.5.x and 2.6.x.

## Manage Spring Cloud Azure libraries' versions in your application

### Step 1: Decide which Spring Cloud Azure version to use

For Spring Cloud Azure, a lot of things changed from version 3.x to version 4.x. You can refer to the [reference doc](https://microsoft.github.io/spring-cloud-azure/4.0.0-beta.3/4.0.0-beta.3/reference/html/index.html#what-is-new-in-4-0-since-3-10-x) to get more information. 
 - 4.x is suggested to use if you are creating a new project.
 - If you already used 3.x, it's suggested to upgrade to 4.0. If you don't want to upgrade in a short time, it's OK to still use 3.x.


### Step 2: Add `<dependencyManagement>` in your pom.xml

#### If Spring Cloud Azure 3.x is used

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

For the version of azure-spring-boot-bom and azure-spring-cloud-dependencies, the following table shows compatible Spring Boot version.

| azure-spring-boot-bom | azure-spring-cloud-dependencies | Compatible Spring Boot Version | Compatible Spring Cloud Version |
|-----------------------|---------------------------------|--------------------------------|---------------------------------|
| 3.6.1                 | 2.6.0                           | 2.5                            | 2020.0                          |
| 3.7.0                 | 2.7.0                           | 2.5                            | 2020.0                          |
| 3.8.0                 | 2.8.0                           | 2.5                            | 2020.0                          |
| 3.9.0                 | 2.9.0                           | 2.5                            | 2020.0                          |
| 3.10.0                | 2.10.0                          | 2.5                            | 2020.0                          |
| 3.10.1                | 2.10.1                          | 2.5                            | 2020.0                          |
| 3.10.2                | 2.10.2                          | 2.5                            | 2020.0                          |
| 3.11.0                | 2.11.0                          | 2.5                            | 2020.0                          |
| 3.12.1                | 2.12.0                          | 2.5 and 2.6                    | 2021.0                          |
| 3.13.0                | 2.13.0                          | 2.5 and 2.6                    | 2021.0                          |
| 3.14.0                | 2.14.0                          | 2.5 and 2.6                    | 2021.0                          |

You can refer to [[ Spring Cloud Azure Timeline ]] to get more information.

#### If Spring Cloud Azure 4.x is used

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-dependencies</artifactId>
      <version>4.0.0-beta.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

For the version of spring-cloud-azure-dependencies, the following table shows each version's compatible Spring Boot version.

| Date       | spring-cloud-azure-dependencies | Compatible Spring Boot Version | Compatible Spring Cloud Version |
|------------|---------------------------------|--------------------------------|---------------------------------|
| 2022-01-18 | 4.0.0-beta.3                    | 2.5 and 2.6                    | 2021.0                          |

You can refer to [[ Spring Cloud Azure Timeline ]] to get more information.






