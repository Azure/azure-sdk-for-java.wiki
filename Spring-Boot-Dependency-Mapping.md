Azure Spring Boot now actively supports both Spring Boot 2.2.x and 2.3.x. 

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


## Version schema in [azure-spring-boot](https://github.com/microsoft/azure-spring-boot) repo
Before we migrated to this repo, we use branches to separate the Spring Boot version for the Azure Spring Boot starters. 

| Azure Spring Boot Release Version| Azure Spring Boot Snapshot Version| Spring Boot Version    | GitHub branch
| :------------------------------: | :-------------------------------: | :--------------------: |:--------------------: 
| 2.1.x                            | 2.1.x-SNAPSHOT                    | 2.1.x.RELEASE          | [2.1.x](https://github.com/microsoft/azure-spring-boot/tree/2.1.x)
| 2.2.x                            | 2.2.x-SNAPSHOT                     | 2.2.x.RELEASE          | [2.1.x](https://github.com/microsoft/azure-spring-boot/tree/2.2.x)
| 2.3.x                            | 2.3.x-SNAPSHOT                    | 2.3.x.RELEASE          | [2.3.x](https://github.com/microsoft/azure-spring-boot/tree/2.3.x)


You could find all of our releases before our migration here https://github.com/microsoft/azure-spring-boot/releases.

## Version schema in [azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) repo

**Note**: The min spring-boot version we supported is **2.2.11.RELEASE**.

| Azure Spring Boot Release Version| Spring Boot Version
| :------------------------------: | :--------------------:
| 3.0.x                            | 2.2.x.RELEASE & 2.3.x.RELEASE
| 3.1.x                            | 2.2.x.RELEASE & 2.3.x.RELEASE


| Azure Spring Cloud Release Version| Spring Boot Version          | Spring Cloud Version
| :-------------------------------: | :---------------------------:| :--------------------:       
| 2.0.x                             | 2.2.x.RELEASE & 2.3.x.RELEASE| Hoxton.SR8     
| 2.1.x                             | 2.2.x.RELEASE & 2.3.x.RELEASE| Hoxton.SR8

## New version schema

Each starter follows such naming convention: azure-spring-boot-stater-xxx. 

