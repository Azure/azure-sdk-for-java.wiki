This repo supports both Spring Boot 2.1.x and 2.2.x. We put them under different folders now. 

## Version mapping between Azure Spring Boot and Spring Boot

| Folder           | Azure Spring Boot Release Version| Azure Spring Boot Snapshot Version| Spring Boot Version    | 
| :--------------: | :------------------------------: | :-------------------------------: | :--------------------: | 
| sdk/spring       | 2.2.x                            | 2.2.x-beta.x                      | 2.2.x.RELEASE          | 
| sdk/spring-2.1.x | 2.1.x                            | 2.1.x-beta.x                      | 2.1.x.RELEASE          | 

## Dependency BOM
We're trying a new version schema which makes our starters to support both Spring Boot version 2.1.x and 2.2.x. Instead, we use Azure Spring Boot BOM to manage the dependency of starters.


