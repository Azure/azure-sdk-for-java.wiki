Azure Spring Boot now actively supports both Spring Boot 2.5.x, 2.4.x and 2.3.x. 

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


## Version schema in [azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) repo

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






## Version schema in [azure-spring-boot](https://github.com/microsoft/azure-spring-boot) repo
This repo is being deprecated and we have migrated starters to the azure-sdk-for-java repo.

| Azure Spring Boot Release Version| Azure Spring Boot Snapshot Version| Spring Boot Version    | GitHub branch
| :------------------------------: | :-------------------------------: | :--------------------: |:--------------------: 
| 2.1.x                            | 2.1.x-SNAPSHOT                    | 2.1.x.RELEASE          | [2.1.x](https://github.com/microsoft/azure-spring-boot/tree/2.1.x)
| 2.2.x                            | 2.2.x-SNAPSHOT                    | 2.2.x.RELEASE          | [2.2.x](https://github.com/microsoft/azure-spring-boot/tree/2.2.x)
| 2.3.x                            | 2.3.x-SNAPSHOT                    | 2.3.x.RELEASE          | [2.3.x](https://github.com/microsoft/azure-spring-boot/tree/2.3.x)


You can find all of our releases before the migration here https://github.com/microsoft/azure-spring-boot/releases.

