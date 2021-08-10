## Spring Community Support Policy
Spring Boot and Spring Cloud follow the [VMware Tanzu OSS Support Policy](https://tanzu.vmware.com/support/oss) for critical bugs and security issues.
- Major versions will be supported for at least 3 years from the release date (but you must run a supported minor version).
- Minor versions will be supported for at least 12 months.

### End of Life

Spring Boot or Spring Cloud releases are marked as "end of life" when they are no longer supported or released in any form. If you are running an EOL version, you should upgrade as soon as possible.

Spring Boot releases are usually marked end of life **21 months** after they were released.

Please note that a version can be out of support before it is end of life. During this time you should only expect releases for critical bugs or security issues.

## Spring Community Releases
### Release Schedule

Spring Boot releases a new major or minor version every six months (in May and November). They aim to release on the 3rd Thursday of the month.

Patch releases are published as necessary.

### Released Versions
#### Spring Boot 
The following releases are actively maintained:

|Version  | Released | OSS Support Until | Expected EoL |
|--|--|--|--|
|2.4.x  |Nov 2020  |  Nov 2021| Aug 2022 |
|2.3.x | May 2020 |  May 2021|  Feb 2022 |
|2.2.x  | Oct 2019 |Oct 2020  | Jul 2021 |

Check here to see the [full list](https://github.com/spring-projects/spring-boot/wiki/Supported-Versions#released-versions) of Spring Boot released versions.

#### Spring Cloud
2020.0 (code name Ilford) is a major release that was released in December 2020 following Spring Framework 5.3 and Spring Boot 2.4. Hoxton was released in November 2019 and will be actively maintained until June 30, 2021 (Supporting the Spring Boot 2.2.x and 2.3.x lines. Hoxton.SR5 added support for Spring Boot 2.3.x). If critical bugs or security issues arise after that period, they will be patched until December 31, 2021.

Check here to see the [full list](https://github.com/spring-cloud/spring-cloud-release/wiki/Supported-Versions#releases) of Spring Cloud released versions.

## Azure Spring Support Policy
### Principal
Align with the Spring community as much as possible.

### Goal
Keep Azure Spring Cloud starters' releases within 1 month from new Spring community releases.

### Version Mapping
The version mapping between Azure Spring and Spring Boot could be found here: [[Spring:-Spring-Boot-Dependency-Mapping]].

### Support Multiple Spring Boot versions 
In the **main** branch we only develop targeting the latest Spring Boot version, which is now Spring Boot 2.5.x. There're mainly two approaches to support other actively maintained Spring Boot versions at the same time:
1. When upgrading the main branch to Spring Boot 2.5 from Spring Boot 2.4.x, we create a branch called spring-boot/2.4.x, and any changes or releases targeting Spring Boot 2.4.x will happen on that branch. 
2. Instead of maintaining an active developing branch, we create a branch from the latest release tag of Spring Boot 2.4.x if we want to release a hotfix or ship a new feature targeting Spring Boot 2.4.x.




