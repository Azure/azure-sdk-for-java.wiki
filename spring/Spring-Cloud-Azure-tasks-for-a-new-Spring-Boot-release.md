# Background

When Spring Boot release a new version, Spring Cloud Azure team should do something to supported latest release version.

Spring boot have the following types of versions:
 - BUILD-SNAPSHOT: Current development release.
 - M[number]: Milestone release.
 - RC[number]: Release Candidate.
 - RELEASE: GA, for General Availability.

You can refer to [Spring Projects Version Naming](https://www.baeldung.com/spring-projects-version-naming) to get more information.


# Tasks For Each Release 

## Snapshot Release
We don't need to do anything about this kind of release.

## Milestone Release And Release Candidate
- [ ] Create a new issue to track the following tasks. Sample: [#27864](https://github.com/Azure/azure-sdk-for-java/issues/27864).
- [ ] Create **draft** PR to upgrade external dependencies' version according to spring-boot-dependencies and spring-cloud-dependencies. Refer to [related readme](https://github.com/Azure/azure-sdk-for-java/blob/aec4c6247ba7ba4de57dd866e3f5511ca4fbd387/sdk/spring/scripts/README.md)
- [ ] Run tests by commands:
  - `/azp run java - spring - tests`
  - `/azp run java - cosmos - tests`
  - `/azp run java - keyvault - tests`
- [ ] Fix the test failures.
- [ ] Close draft PR.

Sample PR: [#24670](https://github.com/Azure/azure-sdk-for-java/pull/24670).

## GA Versions
- Before azure-sdk-for-java in band release
  - [ ] Create a new issue to track the following tasks. Sample: [#27863](https://github.com/Azure/azure-sdk-for-java/issues/27863).
  - [ ] Read spring boot release notes. Sample: [Spring-Boot-2.6-Release-Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6-Release-Notes).
  - [ ] Upgrade external dependencies' version according to spring-boot-dependencies and spring-cloud-dependencies. Refer to [related readme](https://github.com/Azure/azure-sdk-for-java/blob/aec4c6247ba7ba4de57dd866e3f5511ca4fbd387/sdk/spring/scripts/README.md)

- After azure-sdk-for-java in band release.
  - [ ] Update [azure-spring-boot-samples](https://github.com/Azure-Samples/azure-spring-boot-samples)
  - [ ] Update [CHANGELOG](https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/spring).
  - [ ] Update [Reference doc](https://github.com/microsoft/spring-cloud-azure/tree/docs/docs/src/main/asciidoc).
  - [ ] Update [MS docs](https://docs.microsoft.com/en-us/azure/developer/java/spring-framework/).
  - [ ] Update related wiki pages: 
    - [Spring Cloud Azure Timeline](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Timeline)
    - [Spring Versions Mapping](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Versions-Mapping)
    - [Spring Support Multiple Versions](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Support-Multiple-Versions)
