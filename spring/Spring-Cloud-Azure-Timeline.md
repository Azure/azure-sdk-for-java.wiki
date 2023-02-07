

# Spring Cloud Azure Timeline

## What Does This Page Used For?
This wiki page is used to track the timeline for Spring Cloud Azure. So we can get the answer of these questions quickly:
1. When did azure-sdk-for-java repo make external dependencies' versions align to spring-boot-dependencies:x.x.x and spring-cloud-dependencies:y.y.y managed versions.
2. Which version of SpringBoot and SpringCloud does SpringCloudAzure:x.y.z depend on?
3. Which versions of SpringBoot and SpringCloud does SpringCloudAzure:x.y.z compatible with? Did we run unit tests for these versions?

## When Will This Page Be Updated?
1. When making external dependencies' versions align to new version of spring-boot-dependencies or spring-cloud-dependencies, this page should be updated.
2. (Deprecated)In "java - spring - ci" pipeline, unit tests will run after making external dependencies' versions align to specific version of spring-boot-dependencies or spring-cloud-dependencies. When the spring-boot-dependencies or spring-cloud-dependencies updated, this page should be updated.
3. When release a new version of spring-cloud-azure-dependencies / azure-spring-boot-bom / azure-spring-cloud-dependencies, this page should be updated.
4. In "java - spring - compatibility - tests" pipeline, it will tests versions from sdk/spring/spring-cloud-azure-supported-spring.json file which supportedStatus is `SUPPORTED`, so when the supported version changed, this page should be updated.

## Timeline
 - **2023-02-07**: Released spring-cloud-azure-dependencies:4.6.0, which depends on: SpringBoot:2.7.8 and SpringCloud:2021.0.5. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:2.7.8 and spring-cloud-dependencies:2021.0.5.
    - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2023-02-02**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.8 and spring-cloud-dependencies:2021.0.5. 
   - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
   - spring-boot-dependencies:3.0.2 and spring-cloud-dependencies:2022.0.1(feature/spring-boot-3).
 - **2023-01-30**: Make external dependencies' versions align to spring-boot-dependencies:2.7.8 and spring-cloud-dependencies:2021.0.5.
 - **2023-01-20**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.8 and spring-cloud-dependencies:2021.0.5. 
   - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
   - spring-boot-dependencies:3.0.1 and spring-cloud-dependencies:2022.0.0(feature/spring-boot-3).
 - **2023-01-17(feature/spring-boot-3)**: Released spring-cloud-azure-dependencies:5.0.0, which depends on: SpringBoot:3.0.1 and SpringCloud:2022.0.0. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:3.0.1 and spring-cloud-dependencies:2022.0.0.
 - **2022-12-30**: Make external dependencies' versions align to spring-boot-dependencies:2.7.7 and spring-cloud-dependencies:2021.0.5.
 - **2022-12-28**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.7 and spring-cloud-dependencies:2021.0.5. 
   - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
   - spring-boot-dependencies:3.0.1 and spring-cloud-dependencies:2022.0.0(feature/spring-boot-3).
 - **2022-12-19(feature/spring-boot-3)**: Make external dependencies' versions align to spring-boot-dependencies:3.0.0 and spring-cloud-dependencies:2022.0.0.
 - **2022-12-09(feature/spring-boot-3)**: Make external dependencies' versions align to spring-boot-dependencies:3.0.0 and spring-cloud-dependencies:2022.0.0-RC3.
 - **2022-12-07(feature/spring-boot-3)**: Released spring-cloud-azure-dependencies:6.0.0-beta.4, which depends on: SpringBoot:3.0.0-RC2 and SpringCloud:2022.0.0-RC2. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:3.0.0-RC2 and spring-cloud-dependencies:2022.0.0-RC2.
 - **2022-12-06**: Released spring-cloud-azure-dependencies:4.5.0, which depends on: SpringBoot:2.7.6 and SpringCloud:2021.0.5. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:2.7.6 and spring-cloud-dependencies:2021.0.5.
    - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-12-02**: Make external dependencies' versions align to spring-boot-dependencies:2.7.6 and spring-cloud-dependencies:2021.0.5.
 - **2022-11-29**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.6 and spring-cloud-dependencies:2021.0.5. 
   - spring-boot-dependencies:2.6.14 and spring-cloud-dependencies:2021.0.5.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-11-21(feature/spring-boot-3)**: Make external dependencies' versions align to spring-boot-dependencies:3.0.0-RC2 and spring-cloud-dependencies:2022.0.0-RC2.
 - **2022-11-18(feature/spring-boot-3)**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:3.0.0-RC2 and spring-cloud-dependencies:2022.0.0-RC2. 
 - **2022-11-09**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.5 and spring-cloud-dependencies:2021.0.5. 
   - spring-boot-dependencies:2.6.13 and spring-cloud-dependencies:2021.0.5.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-11-04**: Released spring-cloud-azure-dependencies:6.0.0-beta.3, which depends on: SpringBoot:3.0.0-RC1 and SpringCloud:2022.0.0-RC1. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:3.0.0-RC1 and spring-cloud-dependencies:2022.0.0-RC1.
 - **2022-10-31**: Released spring-cloud-azure-dependencies:4.4.1, which depends on: SpringBoot:2.7.3 and SpringCloud:2021.0.3. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:2.7.3 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.6.11 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-10-24**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.5 and spring-cloud-dependencies:2021.0.4. 
   - spring-boot-dependencies:2.6.13 and spring-cloud-dependencies:2021.0.4.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-10-01**: Make external dependencies' versions align to spring-boot-dependencies:2.7.4 and spring-cloud-dependencies:2021.0.4.
 - **2022-09-30**: Released spring-cloud-azure-dependencies:6.0.0-beta.2, which depends on: SpringBoot:3.0.0-M4 and SpringCloud:2022.0.0-M4.
 - **2022-09-26**: Released spring-cloud-azure-dependencies:4.4.0, which depends on: SpringBoot:2.7.3 and SpringCloud:2021.0.3. Unit tests passed when making external dependencies' versions align to:
    - spring-boot-dependencies:2.7.4 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.6.12 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-09-23**: Released spring-cloud-azure-dependencies:4.5.0-beta.1, which depends on: SpringBoot:2.7.3 and SpringCloud:2021.0.3. Unit tests passed when make external dependencies' versions align to:
    - spring-boot-dependencies:2.7.4 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.6.12 and spring-cloud-dependencies:2021.0.4.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-09-26**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.4 and spring-cloud-dependencies:2021.0.4. 
   - spring-boot-dependencies:2.6.12 and spring-cloud-dependencies:2021.0.4.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-09-09**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.3 and spring-cloud-dependencies:2021.0.4. 
   - spring-boot-dependencies:2.6.11 and spring-cloud-dependencies:2021.0.4.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-08-26**: Make external dependencies' versions align to spring-boot-dependencies:2.7.3.
 - **2022-08-22**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.3 and spring-cloud-dependencies:2021.0.3. 
   - spring-boot-dependencies:2.6.11 and spring-cloud-dependencies:2021.0.3.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-07-27**: Make external dependencies' versions align to spring-boot-dependencies:2.7.2.
 - **2022-07-25**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.2 and spring-cloud-dependencies:2021.0.3. 
   - spring-boot-dependencies:2.6.10 and spring-cloud-dependencies:2021.0.3.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-07-05**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.1 and spring-cloud-dependencies:2021.0.3. 
   - spring-boot-dependencies:2.6.9 and spring-cloud-dependencies:2021.0.3.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.6.
 - **2022-06-29**: Released spring-cloud-azure-dependencies:4.3.0, which depends on: SpringBoot:2.7.1 and SpringCloud:2021.0.3. Unit tests passed when make external dependencies' versions align to:
    - spring-boot-dependencies:2.7.1 and spring-cloud-dependencies:2021.0.3.
    - spring-boot-dependencies:2.6.9 and spring-cloud-dependencies:2021.0.3.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.5.
 - **2022-06-26**: Make external dependencies' versions align to spring-boot-dependencies:2.7.1.
 - **2022-06-17**: In "java - spring - compatibility - tests" pipeline, run unit tests:
   - spring-boot-dependencies:2.7.0 and spring-cloud-dependencies:2021.0.3. 
   - spring-boot-dependencies:2.6.8 and spring-cloud-dependencies:2021.0.3.
   - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.5.
 - **2022-05-26**: Released spring-cloud-azure-dependencies:4.2.0, which depends on: SpringBoot:2.6.7 and SpringCloud:2021.0.2. Unit tests passed when make external dependencies' versions align to:
    - spring-boot-dependencies:2.7.0 and spring-cloud-dependencies:2021.0.3-SNAPSHOT.
    - spring-boot-dependencies:2.6.8 and spring-cloud-dependencies:2021.0.2.
    - spring-boot-dependencies:2.5.14 and spring-cloud-dependencies:2020.0.5.
 - **2022-05-10**: Released spring-cloud-azure-native-configuration:4.0.0-beta.1.
 - **2022-05-05**: Released spring-cloud-azure-dependencies:4.1.0, which depends on: SpringBoot:2.6.6 and SpringCloud:2021.0.2. Unit tests passed when make external dependencies' versions align to:
   - spring-boot-dependencies:2.6.7 and spring-cloud-dependencies:2021.0.2. 
   - spring-boot-dependencies:2.5.13 and spring-cloud-dependencies:2020.0.5.
 - **2022-05-05**: Make external dependencies' versions align to spring-boot-dependencies:2.6.7.
 - **2022-04-28**: Make external dependencies' versions align to spring-cloud-dependencies:2021.0.2.
 - **2022-04-26**: In "java - spring - ci" pipeline, run unit tests after making external dependencies' versions align to:
   - spring-boot-dependencies:2.6.7 and spring-cloud-dependencies:2021.0.1. 
   - spring-boot-dependencies:2.5.13 and spring-cloud-dependencies:2020.0.5.
 - **2022-04-21**: In "java - spring - ci" pipeline, run unit tests after making external dependencies' versions align to:
   - spring-boot-dependencies:2.6.6 and spring-cloud-dependencies:2021.0.1. 
   - spring-boot-dependencies:2.5.12 and spring-cloud-dependencies:2020.0.5.
 - **2022-04-21**: Make external dependencies' versions align to spring-boot-dependencies:2.6.6.
 - **2022-03-28**: Released spring-cloud-azure-dependencies:4.0.0, which depends on: SpringBoot:2.6.3 and SpringCloud:2021.0.1. Unit tests passed when make external dependencies' versions align to:
   - spring-boot-dependencies:2.6.5 and spring-cloud-dependencies:2021.0.1. 
   - spring-boot-dependencies:2.5.11 and spring-cloud-dependencies:2020.0.5.
 - **2022-03-25**: In "java - spring - ci" pipeline, run unit tests after making external dependencies' versions align to:
   - spring-boot-dependencies:2.6.5 and spring-cloud-dependencies:2021.0.1. 
   - spring-boot-dependencies:2.5.11 and spring-cloud-dependencies:2020.0.5.
 - **2022-03-23**: In "java - spring - ci "pipeline, run unit tests after making external dependencies' versions align to:
   - spring-boot-dependencies:2.6.4 and spring-cloud-dependencies:2021.0.1. 
   - spring-boot-dependencies:2.5.10 and spring-cloud-dependencies:2020.0.5.
 - **2022-03-10**: Released azure-spring-boot-bom:3.13.1, which depends on SpringBoot:2.6.2 and SpringCloud:2021.0.0.
 - **2022-03-01**: Make external dependencies' versions align to spring-boot-dependencies:2.6.3 and spring-cloud-dependencies:2021.0.1.
 - **2022-03-01**: Released azure-spring-boot-bom:3.14.0 and azure-spring-cloud-dependencies:2.14.0, which depends on SpringBoot:2.6.2 and SpringCloud:2021.0.0.
 - **2022-01-26**: Released azure-spring-boot-bom:3.13.0 and azure-spring-cloud-dependencies:2.13.0, which depends on SpringBoot:2.6.2 and SpringCloud:2021.0.0.
 - **2022-01-18**: Released spring-cloud-azure-dependencies:4.0.0-beta.3, which depends on SpringBoot:2.6.1 and SpringCloud:2021.0.0.
 - **2022-01-11**: Make external dependencies' versions align to spring-boot-dependencies:2.6.2.
 - **2022-01-06**: Released azure-spring-boot-bom:3.12.1 and azure-spring-cloud-dependencies:2.12.0, which depends on SpringBoot:2.6.1 and SpringCloud:2021.0.0.
 - **2021-12-29**: Released azure-spring-boot-bom:3.12.0, which depends on SpringBoot:2.6.1 and SpringCloud:2021.0.0.
 - **2021-12-23**: Make external dependencies' versions align to spring-cloud-dependencies:2021.0.0.
 - **2021-12-07**: Make external dependencies' versions align to spring-boot-dependencies:2.6.1 and spring-cloud-dependencies:2020.0.4.
 - **2021-11-26**: Released azure-spring-boot-bom:3.11.0 and azure-spring-cloud-dependencies:2.11.0, which depends on SpringBoot:2.5.4 and SpringCloud:2020.0.3.
 - **2021-11-19**: Released azure-spring-boot-bom:3.10.2 and azure-spring-cloud-dependencies:2.10.2, which depends on SpringBoot:2.5.4 and SpringCloud:2020.0.3.
 - **2021-11-18**: Released azure-spring-boot-bom:3.10.1 and azure-spring-cloud-dependencies:2.10.1, which depends on SpringBoot:2.5.4 and SpringCloud:2020.0.3.
 - **2021-11-03**: Released azure-spring-boot-bom:3.10.0 and azure-spring-cloud-dependencies:2.10.0, which depends on SpringBoot:2.5.4 and SpringCloud:2020.0.3.
 - **2021-09-26**: Released azure-spring-boot-bom:3.9.0 and azure-spring-cloud-dependencies:2.9.0, which depends on SpringBoot:2.5.4 and SpringCloud:2020.0.3.
 - **2021-09-06**: Make external dependencies' versions align to spring-boot-dependencies:2.5.4.
 - **2021-09-05**: Released azure-spring-boot-bom:3.8.0 and azure-spring-cloud-dependencies:2.8.0, which depends on SpringBoot:2.5.3 and SpringCloud:2020.0.3.
 - **2021-07-26**: Make external dependencies' versions align to spring-boot-dependencies:2.5.3.
 - **2021-07-20**: Released azure-spring-boot-bom:3.7.0 and azure-spring-cloud-dependencies:2.7.0, which depends on SpringBoot:2.5.2 and SpringCloud:2020.0.3.
 - **2021-07-12**: Released azure-spring-boot-bom:3.6.1, which depends on SpringBoot:2.5.0 and SpringCloud:2020.0.2.
 - **2021-07-07**: Make external dependencies' versions align to spring-boot-dependencies:2.5.2 and spring-cloud-dependencies:2020.0.3.
 - **2021-06-23**: Released azure-spring-boot-bom:3.6.0 and azure-spring-cloud-dependencies:2.6.0, which depends on SpringBoot:2.5.0 and SpringCloud:2020.0.2.
 - **2021-05-27**: Make external dependencies' versions align to spring-boot-dependencies:2.5.0.
 - **2021-05-24**: Released azure-spring-boot-bom:3.5.0 and azure-spring-cloud-dependencies:2.5.0.
 - **2021-04-25**: Released azure-spring-boot-bom:3.2.1
 - **2021-04-23**: Make external dependencies' versions align to spring-boot-dependencies:2.4.5 and spring-cloud-dependencies:2020.0.2.
 - **2021-04-23**: Released azure-spring-boot-bom:3.4.0 and azure-spring-cloud-dependencies:2.4.0.
 - **2021-03-30**: Released azure-spring-boot-bom:3.3.0.
 - **2021-03-10**: Released azure-spring-boot-bom:3.2.0.
 - **2021-03-10**: Make external dependencies' versions align to spring-boot-dependencies:2.4.3 and spring-cloud-dependencies:2020.0.1.
 - **2021-01-28**: Released azure-spring-boot-bom:3.1.0.
 - **2021-01-04**: Released azure-spring-boot-bom:3.0.0.
