# Overview

The vision of **Spring Cloud Azure** is offering a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

# Problems 

* One of the main features in Spring Cloud Azure is to autoconfigure the SDK clients, but some autoconfigurations are not supported with our libraries, which will result our user fall back to sdk.
  * Our modules don't cover all SDK's configurations.
      - For example: **CosmosClientBuilder** support `permissions` and `gatewayMode` in sdk, but azure-spring-boot-starter-cosmos doesn't support user configure, if users want to configure these properties, they have to build azure sdk client by themselves instead of leverage our auto-configuration's support.
  * Our modules don't support some credentials supported by sdk.
     - For example: **azure-spring-boot-starter-cosmos** only support AzureKeyCredential but **azure-cosmos** also support TokenCredential.


* Our modules are all based on spring boot, which limits the user's scenarios to use our libaries. 
     - For example: If user only use spring-integration with eventhubs through **azure-spring-integration-eventhubs** library, it should not import spring boot libraries, but **azure-spring-integration-eventhubs** dependends on Spring boot.


- As an open source project base on Spring eco-system, in some scenarios, our modules don't follow Spring's well-known convention, which will increase the learning cost for users who are familiar with Spring.
    - Naming of modules. 
      For starters, we have modules named `azure-spring-boot-starter-cosmos`,`azure-spring-cloud-starter-eventhubs`.
    - Starters should have pom only.   
      <img width="601" alt="" src="https://user-images.githubusercontent.com/4465723/134610787-31bf78fb-e1a5-41d4-96ca-3a809e618df9.png">  
      The spring boot starter convention is that it is responsible for dependency management only. If we look at the code for [spring-cloud-gcp-starters](https://github.com/GoogleCloudPlatform/spring-cloud-gcp/tree/main/spring-cloud-gcp-starters), we will see that their starters are very simple, which allows the user to see very visually what dependencies are introduced by the starter. We should follow this convention too.




- Our dependency structure doesn't have a clear and layered structure compare with Spring.  
    - **azure-spring-cloud-messaging** depends on **azure-spring-integration-core**, which is incorrect and confusing to users. If we look at how Spring organizes these modules, we will find spring has a spring-messaging module and a spring-integration-kafka module, `spring-integration-kafka` is dependent on `spring-messaging`. 
    

* For historical reasons, our modules are divided into **azure-spring-boot-xxx** and **azure-spring-cloud-xxx**
   * This increases user's learning cost, users may not know the difference between the two and don't how to choose.
   * This increase maintenance costs, some codes need to be maintained in two modules that can't be shared very well.




# Goals
The main goal is to make it easier and more convenient for users to use Azure service with Spring. 
* Simplify users' configuration, make it easier for users to configure Azure service.
* Users are not blocked to use Azure SDK features.
* Support all programming models supported by Spring which can be integrated with our Azure service.
* Make the dependency structure between azure Spring modules clearer, each project has clear responsibility.
* Make our modules more Spring native, follow Spring's convention, reduce our customer's learning effort.
* Enable users with different Spring abstractions such as Spring Data, Spring Integration, Spring Security to integrate Azure service easily.
* Support all credentials supported by SDK(services).
* Make it easy to support a new azure sdk.




# Analysis
In order to achive the goals:
1. We redesigned our [core module](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Core-design), which provides an abstraction layer between upper Azure Spring projects and Azure SDKs. 
2. We redesigned our [modules](https://github.com/Azure/azure-sdk-for-java/wiki/Design-for-directory%2C-module-name-and-package-path-for-Spring-Cloud-Azure-messaging), broke our directory down from one to many, and unified the naming of our modules.
3. To follow the Spring messaging's programming model, we reorganized [Azure Spring Cloud Messaging](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Messaging-design) projects to follow Spring abstraction of messaging projects.
4. To follow the Spring Security's programming model, we made a design for [Spring Security Azure](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Security-for-Azure-design).

## Support all programming models supported by Spring 
 * Spring provides different layered abstractions such as Spring integration, Spring Data, Spring Cloud Stream, etc. We should enable users to integrate our Azure services with these different abstractions.

* Below is an [example ](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxtb6O4Fv41lfZ%2ByAgwJsnHSdrOSjsjdW91tTOfVg44hC3BWSBtMr%2F%2B2mADxobQvBDaaVW1%2BAUDz%2BNzfM7xyw2Yr3dfYrRZfSMeDm8sw9vdgNsby7LAeEz%2FsZx9njOx7TzDjwMvzzLLjMfgJ%2BaZBs%2FdBh5OpIopIWEabORMl0QRdlMpD8UxeZGrLUkoP3WDfKxkPLooVHP%2FCrx0xb%2FCGpf5v%2BPAX4knm840L1kjUZl%2FSbJCHnmpZIG7GzCPCUnzq%2FVujkMGnsAlv%2B%2B%2BobR4sRhHaZcb3P0f2IeR%2F%2F3B%2Fva8Wf0e%2FGn%2BMwJW3swzCrf8i7%2BiCNMc3n6S7gUUyUuwDlkhmCUpilNOFn0smK1IHPwkUYpCmsMyROX7IAznJCRx1gZwbmcA0DecqW%2FPH%2FiM4xTvKln8a75gssZpvKdVeOnIFp2E9y1o8%2FRLyZRZ9KRVhSaH04d47%2FCLxovn%2FZf2JhT5IS7bt7o2LyqK5lGY4jhCKZ6RbeQlVZroReXbyqyMvFcQaU76JfJufje%2FvxSR9hj8CkTGZL79Ed9%2B%2Bfk0B7uHv%2F81vf%2BFI%2BAoRCoE%2BjHZblTg2ztGnY5CZ6KFaNdopcmRSTI1IBo6EE3DaiZJgu%2B1WJn20Vi1Y388VmKYszqCU%2B9h58NGgeYJLZ%2FQyA0DBkIdpph1aOxxoX9ZBSl%2B3CCXlb7QkZ1phnTNdIJJL5eyLri%2Fv506TqZNYvKEKyWes3AgK%2FFj5LHnVsqW2Y9Wg7STfVivVFCf9Im5OpgmmziI%2FBHtPfSdT0T9%2FDiJUmui9NZpn7iBJtzWOEmQT68GipwFTVXOexVzVQNy6NLdQDGzjamCmdMnZLAJsrhofnioQaD2tF51m2qWrAM3Zo3jmOq3GA8UOAfamqG4T%2BTGTf3NQykdj8l6TaJkoOiNxxpDBvSJnurXxBi5KRl0p5sC1Tju1xJxFGSw5%2BNHniRxuiI%2BiVB4V%2BbOZOzKOl8J2XDE%2FsFpuuf%2BItqmRMaTwhjvv7P7P0GR%2FMGbyxK3Oym15yl3Gz9nz30FKcJWT8g2dnEbFFzfU0%2FXx6005%2FUYTq0cxzhEafAsB4jOz%2BD4CAYlIM9Jp2PYEqGfzAOUZqkHHAfZAMEzr0atNSxqJ0Oi9lWSejUGwaAYFOp9GAyC6VgWTsN6U9JpD4tbNYb0IZ0HGITDYhC8WQY9lKyubwk5w6LTvjqdw6BlPCxa4NVpedtSNhkUnVZjWCybN1C4voSj3Tj%2F0uhoA9jN0QZncLT102sqbG93Ah1Mu867TlrwfJvzrvYAjIZdkH6vXP8oNRtNlbqMJZpNvtZuelB7gXFXo31Y4RLQGGUNohT7MX0FEl1GlbXrhe6qbCoLowgAVYVFdNJzq7ZWhtshvUQU9kyIOub1ENV%2FgjrR%2BXYX6RRTxAe1eTEj%2Bo5Gi%2BtHZ7uKjRjXDml%2BsTDzsOYflntoN06BuyHZeqMkjTFajxYBhTse8UUwvSktIfHdlxRMZDGzoSIFltnrMKDO%2FGrwHSiaZk1pjVU0tes1LoYmHFTk%2BMTo4okKZ9pV4QwrQAyvH4%2B6UOCjJz7hsFwHeMxcea%2Fxxb54GdYkm3jvVwzsAx2FoMaU1a55u9yw0%2BjLLQhJR5mHQUFEbrpFKXUfBoqjbX6C0njuaHyEca%2FAWq3AuiRaBv6W%2B8qbmLg4SQaL79g2DqFbOFv9oNu4MjhDlylSgfBQ7XnTMA6CerEuq%2F0Gtcc%2BEBIq8FUCEO4qCL2vaE%2B27N2osnCfRGoW44SOag8COLOW9Q0JS0QKWpjtYY1H9gh%2Bn0xj8oRTd9VokZ4e1jAnZwlrnMTQpcJE1X0bEclvevU0Q2ufOoz7a4M703cXO4LqktaaXZMPxty%2B6c%2BwOd6uadkSpttIcjnVdtIkjqxtzLq2OUuMTkhwxWjXDzRn93n5rQ8kYNu%2FSv1X4xDUJSJ3G%2FhtJ0lD64dWpOGzqzNBkxXasMvtOswrgBnrqYFL%2BUALHD6QJGBWFq2yIGlK1pUKn8PAZwUpqUkGHcPCIMLzYvd4DyPOuGYQ6ALpuiX2zqWkxlQjfO%2BcAlibazOvTUFxSMDQFdfl9ZEJaj6eXR8uGjSS2pbjHGwrV8QX026WGsO4sZyQGc7JBkUS486%2FW3YWxMzNzbDPDEx%2FgX6jb0x%2F6fMN7dV%2FbqxcLIwltfVGS7QOwn1%2B%2B5pEJMmsAqlKkrHOKhibXVG0oCa3n%2FWikfwGv1n2pHicxaIy4hqyh4vXpld%2B%2Fh%2FWzwOBFDGWmx12UaQEgjDDkObcsmvWOGQoQcrFobpmUVf01aOascpmcqKKEvaH0UUzOGFQUCbq5N%2FPKpTg0tTnrKppMYQzOwlm0GhwLioXWOf1GcaQIy7nZLhXn5ylfPGa9Tn66kdkgIgvEbeUny9%2FWqaDMs2eVcv0AyszsyTKNDpLuxR5nH1ITd2zwnXgeXmbuWOYbaFnBTkmGyZ6iXgkZO8Cbws45wKh7H0AmII5C9dK78z1vq5TVHfta3qG0mmKW4v%2BUmo2yPRKUXME2bJU0c6%2BLLDZigKRj5KywK%2B0VO%2BXWbLonNVMWWR4PUW2co1yI5gVgvihaD4UzYei%2BVA051I0lPFGXaOxXnNCJbsScS%2BAE6m6B5zEKoW5Ecvpo41T6ihx3UNTRoN78OoDcEbGJwDGpuw55KljrV5RhSyXCb6Mf60ujHznzl3dv9atau7XubPeiHN3MCrVnxdYi0pBwxGeXE9xqaLj%2FTpyo5zCVmBekRy7T8k5bevX%2BSWnXHcjrbopF%2BF0XjrVVeLEXsbq4o3Wkxz7X7zR%2Bt6%2FkPgYcqgJatYa9jrsAHVrkrDeFsJue7z9o2LRLRrNuez0Mgli%2Baw3PpuomWDsbvHpJrEuzJlTMxV0nOkU3jnObdFzplprCmfytrwP8gryNNOPY6dP8tSJ3SbyJKf5g8JysbtmA6Jp9sihkPYOHMrL3z9ILPwtzeFXpqURxIstGwPHHLBz8iLeA6dYaSy%2B03ZgWsM6dcN%2BT6cadSWr86YpMKzDG%2BD1968dWPPemYHpuYHVhySKmWOh5WBNe50vHqFnbHp1xo4nSSx5O7zV5%2BxsNojJDY94VzgqY93g7v8%3D)to demonstrate Spring's layered structure.
![image](https://user-images.githubusercontent.com/4465723/134799687-e49c28d4-bfcb-4fc3-887b-8a2ad48233b9.png)

* To integrate with Kafka, user may use `spring-kafka`,`spring-integration-kafka`,`spring-cloud-stream-binder-kafka`. It all depends on the programming model user want to use. 
* User should only care spring's abstraction, user don't need to care about interface in AzureSDKs, in order to achieve this goal, we need to redesign our project, including:
  1. Redesign modules' dependency structure, provide a layered structure.
  1. Spring has different Spring abstractions, like Spring Security, Spring Messaging, Spring Data, we should provide implementations based on these programming modles and Azure.
  
  Here is the graph about the expected relation between spring native and spring cloud azure.
  
  * ![image](https://user-images.githubusercontent.com/4465723/130408501-3df54b1a-2624-4721-8839-355b355da7dd.png)

From the picture above, we can see the design of Azure Spring Core is fundamental, it provides the necessary support for the upper layers.
Check [Spring Cloud Azure Core design](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Core-design) for more infomation about the design.


## Spring Cloud Azure dependency 
Spring Cloud Azure has many different libraries, their dependencies structure is an important reflection of project's complexity and maintainability. 
The goal include: 
1. All libraries, such as Azure SDKs, Spring starters, autoconfigure, poms, etc, they are placed in a unidirectional hierarchical dependency structure.
2. It should be easy to add a new Azure SDK, only a few steps such as add some dependencies, implement several interfaces.
3. The dependency structure covers Spring 's abstraction.
   - For example, for servicebus, except providing **azure-spring-cloud-starter-stream-servicebus**, we should also provide azure-spring-messaging, azure-spring-integration-servicebus.



### Expected structure for Spring Cloud Azure Starter.
- This is the expected structure about Spring Cloud Azure Starters. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-auto-configure-design) for more info.
- ![image](https://user-images.githubusercontent.com/4465723/134799538-20e0c960-291d-4eaf-a08c-9c47423ad3db.png)


### Expected structure for Azure EventHubs.
- This is the expected structure for Azure EventHubs. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Messaging-design#spring-support-for-azure-event-hubs) for more info.
<IMG  src="https://user-images.githubusercontent.com/63028776/131219636-b82d5353-763f-4866-a6e9-c4723a90224d.png"  alt="image"/>



### Expected structure for Service Bus
- This is the expected structure for Service Bus. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Messaging-design#spring-support-for-azure-service-bus) for more info.
<IMG  src="https://user-images.githubusercontent.com/63028776/131219618-6ac96208-f8f2-4fe4-8100-968a19c2ea54.png"  alt="image"/>


## Design each module based on Spring framework


| Design Doc   | Developer   |  
|--|--|
| [Spring Cloud Azure Core design] | [saragluna](https://github.com/saragluna) | 
| [Spring Cloud Azure auto configure design]| [chenrujun](https://github.com/chenrujun) |
| [Spring Security for Azure design]| [chenrujun](https://github.com/chenrujun) |   
| [Spring Cloud Azure Messaging design]|[yiliuTo](https://github.com/yiliuTo)|
| [Design for directory, module name and package path for Spring Cloud Azure messaging]|[yiliuTo](https://github.com/yiliuTo)|








## Success Criteria
- All Spring cloud azure 4.0 libraries release.
- All tests(IT/UT) pass with test Coverage > 90%


[Spring Cloud Azure auto configure design]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-auto-configure-design
[Spring Cloud Azure Core design]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Core-design
[Spring Security for Azure design]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Security-for-Azure-design
[Spring Cloud Azure Messaging design]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-Messaging-design
[Design for directory, module name and package path for Spring Cloud Azure messaging]: https://github.com/Azure/azure-sdk-for-java/wiki/Design-for-directory%2C-module-name-and-package-path-for-Spring-Cloud-Azure-messaging
[Support all data plane sdk]: https://github.com/Azure/azure-sdk-for-java/wiki/Azure-Spring-support-all-data-plane-sdk-design
[comment]: <> (Design for releasing Spring Cloud Azure 4.0 libraries .)
[comment]: <> (Docs for Spring Cloud Azure 4.0 Migration )