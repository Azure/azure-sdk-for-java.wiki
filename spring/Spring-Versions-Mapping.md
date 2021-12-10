
## Spring Cloud Azure support policy

**Spring Cloud Azure** support policy is same to [Spring Boot OSS support policy](https://spring.io/projects/spring-boot#support). Current supported versions are 2.5.x and 2.6.x.

Table: Version mapping between Spring Boot and Spring Cloud Azure

| Spring Boot | Initial release | End of Support | Compatible Spring Cloud Azure versions  |
| ----------- | --------------- | -------------- | --------------------------------------- |
| 2.5.x       | 2021-05-20      | 2022-05-19     | 3.6.0-3.11.0, 4.0.0-beta.1-4.0.0-beta.2 |
| 2.6.x       | 2021-11-17      | 2022-11-24     | Not supported yet                       |

 - It's suggest to use the latest compatible version.
 - The next version of Spring Cloud Azure is 4.0.0, it will be released around 2022-12-20.

## Manage Spring Cloud Azure libraries' versions in your application

### Step 1: Decide which Spring Cloud Azure version to use

For Spring Cloud Azure, a lot of things changed from version 3.x to version 4.x. You can refer to the [reference doc](https://microsoft.github.io/spring-cloud-azure/docs/4.0.0-beta.2/reference/html/index.html#what-is-new-in-4-0-since-3-10-x) to get more information. 
 - 4.x is suggested to use if you are creating a new project.
 - If you already used 3.x, it's suggested to upgrade to 4.0. If you don't want to upgrade in a short time, you can still use 3.x.


### Step 2: Add `<dependencyManagement>` in your pom.xml

#### If Spring Cloud Azure 3.x is used

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-boot-bom</artifactId>
      <version>3.11.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>azure-spring-cloud-dependencies</artifactId>
      <version>2.11.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

For the version of azure-spring-boot-bom and azure-spring-cloud-dependencies, the following table shows all supported versions. The latest version(3.11.0 and 2.11.0) is suggested to use.

| Spring Boot | azure-spring-boot-bom | azure-spring-cloud-dependencies |
| ----------- | --------------------- | ------------------------------- |
| 2.5.x       | 3.6.0 - 3.11.0        | 2.6.0 - 2.11.0                  |
| 2.6.x       | Not supported.        | Not supported.                  |


#### If Spring Cloud Azure 4.x is used

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.azure.spring</groupId>
      <artifactId>spring-cloud-azure-dependencies</artifactId>
      <version>4.0.0-beta.2</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

For the version of spring-cloud-azure-dependencies, the following table shows all supported versions. The latest version(4.0.0-beta.2) is suggested to use.

| Spring Boot | spring-cloud-azure-dependencies | 
| ----------- |-------------------------------- |
| 2.5.x       | 4.0.0-beta.1 - 4.0.0-beta.2     |
| 2.6.x       | Not supported yet.              |







