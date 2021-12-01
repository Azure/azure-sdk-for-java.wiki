Spring Cloud Azure now actively supports Spring Boot 2.5.x, and will soon support Spring Boot 2.6.x. 

## Getting Started
This section will walk you through how to set up a Spring Boot application will Spring Cloud Azure dependencies.

### If Spring Boot 2.5 is used

Step 1: Generate a Spring Boot project from [start.spring.io](https://start.spring.io/), which will have `spring-boot-starter-parent` as its parent.
```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>2.5.7</version>
  <relativePath/> <!-- lookup parent from repository -->
</parent>
```

Step 2: Add a \<dependencyManagement> section in the pom.xml if your pom doesn't have one.
```xml
<dependencyManagement>
  <dependencies>
  </dependencies>
</dependencyManagement>
```

Step 3: Add the Spring Cloud dependencies to the \<dependencyManagement> section if any Spring Cloud dependencies will be used.
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-dependencies</artifactId>
  <version>2020.0.4</version>
  <type>pom</type>
  <scope>import</scope>
</dependency>
```

Step 4: Add the `azure-spring-boot-bom` and `azure-spring-cloud-dependencies` to the \<dependencyManagement> section.
```xml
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
```

### If Spring Boot 2.6 is used
We haven't supported Spring Boot 2.6 yet and will support it in our next release.


### Other Spring Boot versions
Other Spring Boot versions are not actively supported anymore, please upgrade to Spring Boot version 2.5.x or later.



## Dependency BOM
The recommended way to include Azure Spring Boot dependencies into your project is using the [BOM](https://search.maven.org/artifact/com.azure.spring/azure-spring-boot-bom). Adding this section into your project pom file:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.azure.spring</groupId>
            <artifactId>azure-spring-boot-bom</artifactId>
            <version>${azure-spring-boot-bom-version}/version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
```xml
<!-- For Azure Spring Cloud components -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.azure.spring</groupId>
            <artifactId>azure-spring-cloud-dependencies</artifactId>
            <version>${azure-spring-cloud-bom-version}/version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
### Change logs
[Azure Spring Boot BOM / CHANGELOG](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/boms/azure-spring-boot-bom/CHANGELOG.md).  
[Azure Spring Cloud Dependency BOM / CHANGELOG](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/boms/azure-spring-cloud-dependencies/CHANGELOG.md).


## Version schema

**Note**: The minimum Spring Boot version we supported is **2.2.11.RELEASE**. Each starter starts with the prefix of azure-spring-boot-stater. 

| Azure Spring Boot Release Version| Spring Boot Version
| :------------------------------: | :--------------------:|
| 3.0.x - 3.2.x                    | 2.2.x & 2.3.x|
| 3.3.x - 3.5.x                    | 2.4.x|
| 3.6.0 - current                  | 2.5.x|



| Azure Spring Cloud Release Version| Spring Boot Version          | Spring Cloud Version
| :-------------------------------: | :---------------------------:| :--------------------:       
| 2.0.x - 2.2x                      | 2.2.x  & 2.3.x               | Hoxton.SR5+     |
| 2.3.x - 2.6.x                     | 2.4.x                        | 2020.x       |
| 2.7.x - current                   | 2.5.x                        | 2020.0.3+       |







