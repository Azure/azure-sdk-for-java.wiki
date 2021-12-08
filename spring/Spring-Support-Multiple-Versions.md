
## Spring Boot support policy

 - Refer to [spring-boot/support](https://spring.io/projects/spring-boot#support) to get currently supported versions.

## Spring Cloud support policy

 - Refer to [Spring Cloud Support Policy](https://github.com/spring-cloud/spring-cloud-release/wiki/Supported-Versions#spring-cloud-support-policy) to learn Spring Cloud support policy.
 - Refer to [spring-cloud/overview](https://spring.io/projects/spring-cloud#overview) to learn the version mapping between Spring Boot and Spring Cloud.

## Spring Cloud Azure support policy

Please refer to [[Spring Versions Mapping]] to get more information about:
1. Spring Cloud Azure support policy
2. Manage Spring Cloud Azure libraries' versions in your application

### How to support multiple Spring Boot versions
Spring Boot support multiple versions. Now it's spring-boot:2.5.x and spring-boot:2.6.x. How does Spring Cloud Azure support multiple Spring Boot versions?

2 solutions come into mind:

1. Keep multiple active developing branches.  
   _When upgrading the main branch to Spring Boot 2.5 from Spring Boot 2.4.x, we create a branch called spring-boot/2.4.x, and any changes or releases targeting Spring Boot 2.4.x will happen on that branch._
2. Checkout branches from release tags.  
   _Instead of maintaining an active developing branch, we create a branch from the latest release tag of Spring Boot 2.4.x if we want to release a hotfix or ship a new feature targeting Spring Boot 2.4.x._

To compare these two approaches:  

| Approach | Pros | Cons |
| -------- | ---- | ---- |
|#1: multiple active developing branches | Easy for customers to find out the version mapping between Azure Spring and Spring Boot. |1. In a mono repo, we need to merge the main branch frequently to sync changes from other components. <br/> 2. The engineering system is based on the assumption that we only have one active developing branch, it will require the system to make changes if we adopt multiple active branches.|
|#2: develop & release from latest release tags |No need to sync the main branch periodically.|Need to check out a new branch from a release tag and then develop targeting that.|

❗ After discussing with our engineering team, we decided to adopt the **second approach, develop & release from the latest tags** to support other active Spring Boot versions.

### Tasks for a new Spring Boot release
 - Refer to [[ Spring Cloud Azure tasks for a new Spring Boot release ]].


