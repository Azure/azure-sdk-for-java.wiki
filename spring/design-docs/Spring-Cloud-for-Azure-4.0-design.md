# Overview

The vision of **Spring Cloud Azure** is offering a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

# Problems 

* One of the main features in Spring Cloud Azure is to autoconfigure the SDK clients, but some autoconfigurations are not supported with our libraries, which will result our user fall back to sdk.
  * Our modules don't support all SDK's configurations.
      - For example: **CosmosClientBuilder** support `permissions` and `gatewayMode` in sdk, but azure-spring-boot-starter-cosmos doesn't support user configure, if users want to configure these properties, they have to build azure sdk client by themselves instead of leverage our auto-configuration's support.
  * Our modules don't support some credentials supported by sdk.
     - For example: **azure-spring-boot-starter-cosmos** only support AzureKeyCredential but **azure-cosmos** also support TokenCredential.


* Our modules are all based on spring boot, which limits the user's scenarios to use our libaries. 
     - For example: If user only use spring-integration with eventhubs through **azure-spring-integration-eventhubs** library, it should not import spring boot libraries, but **azure-spring-integration-eventhubs** dependends on Spring boot.


- As an open source project base on Spring eco-system, in some scenarios, our modules don't follow Spring's well-known convention, which will increase the learning cost for users who are familiar with Spring.
    - Naming of modules. 
      For starters, we have modules named `azure-spring-cloud-stream-binder-servicebus-queue`,`azure-spring-boot-starter-cosmos`,`azure-spring-cloud-starter-eventhubs`.
    - Starters should have pom only. 
      ![image](https://user-images.githubusercontent.com/4465723/134610787-31bf78fb-e1a5-41d4-96ca-3a809e618df9.png)
      The spring boot starter convention is that it is responsible for dependency management only. If we look at the code for [spring cloud aws](https://github.com/awspring/spring-cloud-aws), we will see that their starter is very simple, which allows the user to see very visually what dependencies are introduced by the starter. We should follow this convention too.




- Our dependency structure doesn't have a clear and layered structure compare with Spring.  
    - **azure-spring-cloud-messaging** depends on **azure-spring-integration-core**, which is incorrect and is confusing to users. If we look at how Spring organizes these modules, we will find spring has a spring-messaging module and a spring-integration-kafka module, `spring-integration-kafka` is dependent on `spring-messaging`. 
    

*For historical reasons, our modules are divided into **azure-spring-boot-xxx** and **azure-spring-cloud-xxx**
   * This increases user's learning cost, users may not know the difference between the two and don't how to choose.
   * This increase maintenance costs, some codes need to be maintained in two modules that can't be shared very well.




# Goals
The main goal is to make it easier and more convenient for users to use azure service with Spring. 
* Simplify users' configuration, make it easier for users to configure azure service.
* Users are not blocked to use azure SDK features.
* Support all programming models supported by Spring which can be integrated with our azure service.
* Make the dependency structure between azure Spring modules clearer, each project has clear responsibilities.
* Make our modules more Spring native, follow Spring's convention, reduce our customer's learning effort.
* Enable users with different Spring abstractions such as Spring Data, Spring Integration, Spring Security to integrate azure service easily.
* Support all credentials supported by SDK(services).
* Make it easy to support a new azure sdk.




# Analysis

## Support all programming models supported by Spring 
 * Spring provides different layered abstractions such as Spring integration, Spring Data, Spring Cloud Stream, etc. We should enable users to integrate our Azure services with these different abstractions.

* Below is an [example ](https://viewer.diagrams.net/?tags={}&highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxbc6M2FP41nmkfvGMQwvZjYifbme7OpM10uvvUkUHGNBi5gBN7f30lkAAhgYkvmGSTySTogoDv0zk65%2BgyALP17nOENquvxMXBwBy5uwGYD0zTtIBN%2F7GcfZYzBpMsw4t8N8syioxH%2FwfmmSOeu%2FVdHEsVE0KCxN%2FImQ4JQ%2BwkUh6KIvIiV1uSQH7qBnlYyXh0UKDm%2Fu27ySrLnZjjIv837Hsr8WTDnmYlayQq8y%2BJV8glL6UscDcAs4iQJLta72Y4YOAJXLL77mtK8xeLcJi0ucHZ%2F449GHrfHqyvz5vVb%2F4fxr9DYGbNPKNgy7%2F4CwoxzeHtx8leQBG%2F%2BOuAFYLbOEFRwsmijwW3KxL5P0iYoIDmsAxR%2Bd4PghkJSJS2AebwbjK3aLn69vyBzzhK8K6Uxb%2FmMyZrnER7WoWXDi3RSXjfghZPvxRMGXlPWpVosjl9iPcOL288f96ftDeh0Atw0b7ZtnlRUTSPggRHIUrwLdmGblymiV6Uvq3ISsl7BZHGpGMib%2B4m97MLEWmNwc9AZERm2%2B%2FR%2FPOPpxnYPfzzn%2BH%2BFQyFwiwRqRDoRWS7UYFv7hhVOnKdiRai3VEjTbZMkqEBcaQD0RiZ9SRJ8L0WK8M6Gqtm7I%2FHai8GiJbgVHvY%2BbBRoHlCyyc0dAKfgVCFKWIdGrtc6F9WfoIfN8hhpS90ZGeaIVkznWDQy6WsC%2B7v51PbTrVJRJ5wqcS1FzZkJV6EXPbcUtky%2FdFqkGayD%2BuVEuqTLjFXB9N4E%2FmhN6S9h77ziaifHydRak6U3jrtEjdQh9saxzHy6FVPkTOhocp5p2KuakAOXbLrKWbWaKpgZncJGayDLMqb7x9qEKg9rVPdppola9%2BJWOM4ovotwj0FzoaWZijuErlxXX9zUULHY7JekzDuKXrjscaQAV2ip%2Fo1EUZOQnrd6aZANY67tURsBRnseviRJ0mUrIhHQhTcFbm3MnZFnS%2BEbDhi%2F%2BIk2XN%2FEW0TIuNJYYz239j9n6BIfufNpYn5TkrtecrZRs%2Fpc19BirDVY7KNHNwEBdf31NP1cCPNWT2GUyPHEQ5Q4j%2FLAaLzMzg%2BgkEJyHPSaY8sidBPxgFK09QDjvx0gOCZV6PW7Be1kz5R%2BypJvRqDoFcMCvXeDwbBdCwL58h8U9Jp9YtbNYb0IZ0HGIT9YhC8WQZdFK%2BubwnZ%2FaLTujqd%2FaBl3C9a4NVpedtSNukVnWZtWCydN1C4voSjXTv%2FUutoA9jO0QZncLT102sqbG93Ah1M2867ThrwfJvzrlYPjIadn3wrXX8vNBtNFbqMJepNvsZuelB7gXFbo71f4RJQG2X1wwR7EX0FEl5GlTXrhfaqbCoLowgAlYVFdNJzq7ZGhpshvUQU9kyI2sb1ENV%2FgjrR%2BXYX6eRTxAe1eT4j%2Bo5Gi%2BtHZ9uKjRjXDml%2By2qr%2BfvlHlq1U%2BBOQLbuME4ijNbDhU%2FhjoZ8EUxnSktIfPslBRNZzCyoSIFpdDoMqDO%2FGnx7iqZRUVpjFU3teo2LoQl7FTk%2BMbp4osKZtlU4%2FQoQw%2BvHoy4U%2BOiIT9gv1wEeM1feaXyxK176Nckm3vsVA3tPRyGoMWW1a94uN%2BzU%2BnILQpJh6mFQEJGTbFFC3Yee4mgZn6A0ntsaH2HcKbBmI7AOCZe%2Bt%2BW%2B8iYiDo7j3uI7tkaH0M2drW7QrV0ZnKLLFKlAuK%2F2vDEaHQT1Yl1W%2Bw1qj30gJFDgKwUgnJUfuF%2FQnmzZu1Fl4TyJ1G2EYzqqPQjgjErWVyQsESloYTSHNR7ZI%2Fh9Mo3xE06cVa1FenpYw5icJaxxEkOXChOV922EJLvp1dMMjX3qMO6vDe5M313sCKpLWit2TTYYc%2FumO8PmeLumYUuYbiPJ5VTbSZM4srYxqtrmLDE6IcElo10%2F0Jzd5%2BW3PhCfbf8q9F%2BFQ1CViMxt4LedJA2NH1qShhtHZ4LGK7Rhl9t1kFUAt6yn%2Bg7lAy1w8EBin1lZtMqCJAlZlyrcBL7HChJSkQw6hgV%2BiGf57vEORpxxxSDQBdJ1S%2BztS0mNoUb43jkFsDLXZlybgvyQgL4rrsvrIwNUfDyrOlzUaCS1Lds%2B2FamiC%2Bm3Uw1hjEw7YAZzvEGhRLj9n9bdhbErZOZYTcMTG%2BBfqFvTH%2Fp80faq18HZiYWoyW19YZLtPaDfXb7moQkTq0CqUqcss4qjDa7vGhBTW4v7UVD%2BQ1%2BMa1J%2FjiTRWXENWQPF69Nr7zsP6yeBwIpYiw3PewiTwkEYYohzZmza9Y4ZChBysWhukZeV%2FTVo5oxi2YyovIS9ofRRTM4YVBQJupk388qFODS1E1a1TAZwqmdBFNoNDjnlXOss%2FoMY8gRl3NS3MtPTlOeeM3qHH35I1JAxJeIW4rPlz8t1UGpZk%2BrpfqBlRlpEqUanaUdijxOP6Si7lnh2nfdrM3MMUy30LOCDJMNE71YPBKyd4HzHM6ZQCh9HwCmYMbCtdI7c72v6xTlXfuanqF0mvzWvL8Umg0yvZLXHEK2LFW0sy8KLLaiQOSjuCjwSi1V%2B2WazDtnOVMWGV5Pka1MowwEs0IQPxTNh6L5UDQfiuZcioYyXqtrNNZrRqhkVyLuBXAiVfeAk1imMDNiOX20cUodJa59aGpU4x68%2BgCc4egTAGND9hyy1LFWr6hClssYX8a%2FVhdGvnPnrupf61Y1d%2BvcmW%2FEuTsYlerOC6xEpeDIFp5cR3GpvOP9PHKjnMKWY16SHKtLyTlt69f5JadYdyOtuikW4bReOtVW4sRexvLijcaTHLtfvNH43j%2BR%2BIzkUBPUrDXsdNgB6tYkYb0thN32OP%2B9ZNEtas259PQyCWL5rDc%2Bm6iZYGxv8ekmsS7MmV0xFXSc6RTeOc5t0XOmWmsKZ%2FK2vA%2FycvI0049ju0vy1IndOvIkp%2FmDwmKxu2YDomF0yKGQ9hYcysvfP0jM%2FS3N4VeGqRHEiy0bA8ccsHPyIt4Dp1hpLL7TdmCa%2FTp1w3pPpxq1Jav1pinQr8Mb4PX3rx1Y896agem5gdWHJPKZY6HlYEV7nS8eoWdsenXGjidJLHk7vNXn7GzWiMmAR7xLHBWxbnD3Pw%3D%3D)to demonstrate Spring's layered structure.
![image.png](/.attachments/image-fde4f23d-85d8-47b7-8bc0-6b4804042f40.png)

* To integrate with Kafka, user may use `spring-kafka`,`spring-integration-kafka`,`spring-cloud-stream-binder-kafka`. It all depends on the programming model user want to use. 
* User should only care spring's abstraction, user don't need to care about interface in AzureSDKs, in order to achieve this goal, we need to redesign our project, including:
  1. Redesign modules' dependency structure, provide a layered structure.
  1. Spring has different Spring abstractions, like Spring Security, Spring Messaging, Spring Data, we should provide implementations based on these programming modles and Azure.
  
  Here is the graph about the expected relation between spring native and spring cloud for azure.
  
  * ![image](https://user-images.githubusercontent.com/4465723/130408501-3df54b1a-2624-4721-8839-355b355da7dd.png)

From the picture above, we can see the design of Azure Spring Core is fundamental, it provides the necessary support for the upper layers.
Check [Spring Cloud for Azure Core design](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Core-design) for more infomation about the design.


## Spring Cloud for Azure dependency 
Spring Cloud Azure has many different libraries, their dependencies structure is an important reflection of project's complexity and maintainability. 
The goal include: 
1. All libraries, such as Azure SDKs, Spring starters, autoconfigure, poms, etc, they are placed in a unidirectional hierarchical dependency structure.
2. It should be easy to add a new Azure SDK, only a few steps such as add some dependencies, implement several interfaces.
3. The dependency structure covers Spring 's abstraction.
   - For example, for servicebus, except providing **azure-spring-cloud-starter-stream-servicebus**, we should also provide azure-spring-messaging, azure-spring-integration-servicebus.



### Expected structure for Spring Cloud Azure Starter.
- This is the expected structure about Spring Cloud Azure Starters. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-design) for more info.
- ![image-20210823153930010](https://user-images.githubusercontent.com/4465723/130409119-92064fbd-b925-45ac-8681-bd47b34c5cfd.png)


### Expected structure for Azure EventHubs.
- This is the expected structure for Azure EventHubs. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Messaging-design#spring-support-for-azure-event-hubs) for more info.
<IMG  src="https://user-images.githubusercontent.com/63028776/131219636-b82d5353-763f-4866-a6e9-c4723a90224d.png"  alt="image"/>



### Expected structure for Service Bus
- This is the expected structure for Service Bus. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Messaging-design#spring-support-for-azure-service-bus) for more info.
<IMG  src="https://user-images.githubusercontent.com/63028776/131219618-6ac96208-f8f2-4fe4-8100-968a19c2ea54.png"  alt="image"/>


## Design each module based on Spring framework


| Design Doc   | Developer   |  
|--|--|
| [Design for spring-cloud-azure-core] | [saragluna](https://github.com/saragluna) | 
| [Spring Cloud Starter design]| [chenrujun](https://github.com/chenrujun) |
| [Design for azure-spring-security]| [chenrujun](https://github.com/chenrujun) |   
| [Design for azure-spring-messaging]|[yiliuTo](https://github.com/yiliuTo)|



## Success Criteria
- All Spring cloud azure 4.0 libraries release.
- All tests(IT/UT) pass with test Coverage > 90%


[Design for spring-cloud-azure-core]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Core-design
[Design for azure-spring-security]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Security-for-Azure-design
[Design for Azure-spring-data]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-cloud-for-Azure-Spring-Data-Design
[Design for azure-spring-integration]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Messaging-design
[Design for azure-spring-messaging]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Messaging-design
[Design for azure-spring-cloud stream]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Messaging-design
[Spring Cloud Starter design]: https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Azure-design
[Support all data plane sdk]: https://github.com/Azure/azure-sdk-for-java/wiki/Azure-Spring-support-all-data-plane-sdk-design


[comment]: <> (Design for releasing Spring Cloud for Azure 4.0 libraries .)
[comment]: <> (Docs for Spring Cloud for Azure 4.0 Migration )
[comment]: <> (Design for Unify doc and wiki)
[comment]: <> (| [Design for Azure-spring-data]| zhihao | )