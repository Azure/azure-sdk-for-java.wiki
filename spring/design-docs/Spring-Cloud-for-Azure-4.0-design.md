# Overview

The vision of **Spring Cloud for Azure** is offering a convenient way to interact with **Azure** provided services using well-known Spring idioms and APIs for Spring developers.

# Problems and Scopes

* Difficult to use
  * our modules don't support all sdk's configurations, in some special  scenario, user will fall back to sdk.
  * our modules don't support some credentials supported by sdk, user will fall back to sdk.
  * our modules are all based on spring boot, which limits user's scenario to use spring libaries.
* Difficult to learn
  * our modules don't follow spring's well-known convention, which leads our users easy to go wrong and a high learning cost.
  * our dependency structure doesn't have a clear layer structure compare with spring.
* Difficult to contribute
  * our modules are divided in to spring boot group and spring cloud group
    * there is no much value to do this
    * increase user's learning cost
    * duplicated codes 



# Goals
The main goal is to make it more easy and more convenient for users to use azure service with spring. Which means:
* Make our modules more spring native, reduce our customer's learning effort.
* Make the dependency structure between azure spring modules clearer, each project has clear responsibilities.
* Make it easier for users to configure azure service.
* Support all credentials supported by SDK(services).
* Users are not blocked to use azure SDK features.
* Make our users have a consistent programming model based on the spring ecosystem.
* Enable users with different Spring abstractions such as spring data, spring integration to integrate azure service easily.
* Prepare for supporting all data plane SDK.





# Analysis

## Make our users have a consistent programming model based on the spring ecosystem.
 * spring provides different layered abstractions, and we should enable users to be able to integrate our Azure services with different abstractions such as spring integration, spring data, spring cloud stream, etc.

* Below is an [example ](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxrb6M4F%2F41kfb9kBFgDMnHNmlmpZ2Rulu92plPKwccwpbgLJC2mV%2B%2FNtjcbBJyAzrbqmrxBQPPc87x8fFlBGabt88R2q6%2FEhcHI0Nz30ZgPjIMA9gW%2Fcdy9lnOBOhZhhf5bpZVynjyf2CeqfHcne%2FiuFIxISRI%2FG010yFhiJ2kkoeiiLxWq61IUH3qFnlYynhyUCDn%2Fum7yZp%2FhWEX%2Bb9i31uLJ%2BvWNCtZIufZi8gu5M8bGWBhLvT5Q1a8QaIt%2FqHxGrnktZQFHkZgFhGSZFebtxkOGLYCtuy%2BRUNp%2Ft4RDpM2Nzj737AHQ%2B%2Fbo%2Fn1Zbv%2B1f9d%2F3sMjKyZFxTsOCBfUIhpDm8%2FTvYCqfjV3wSsENzHCYoSziV9LLhfk8j%2FQcIEBTSHZaz8IJiRgETpvUDTJkjT0jsj8owrJdDOSnjzC%2BnOu7R8RZsv5a%2FSH5ov48Bf%2FQVHCX4rZXFcPmOywUm0p1V46dgU0siFGJo8%2FVqIhJ6L7LokDxaXE8TF0Msbz5%2F3BxVbFHoBLto32jYvKormUZDgKEQJvmeCF5cJpxelbyuyUjE4QST0STci4SI8WTkqkbCcCV6umkVifvcwWcxuRL1pg%2F8C9RGZ7b5H888%2Fnmfg7fGvf3T3%2F8EYWBL1EuXM5G0bUM6tNFqK6prM0QGpa6TJqpKkK0DUVCDqmtFMUgW%2BU7HSzS6wOkCTjJXogY2W4NQl7HrYSNA8o9UzGjuBz76sDlPaiWKXm4nXtZ%2Fgpy1yWOkrdTqYLUk2zIrouc4r4DwKW8aYDFsJp0mXKMldb7yN%2FNAbU8GgHzc4nEQzxkSSr2mXuIEm3DY4jpFHrwaKnAF1WTM7VUzZZnHokreBYmZqUwkzq0vIYBNkUd788FCDQJa0Tm2b7EhsfCdijeOI2rcIDxQ4C5qKzrNL5OwmeXNRQntQstmQMB4oeratcD1Al%2BjJY5cIIychgxa6KZDd2W49EUtCBrsefuJJEiVr4pEQBQ9F7n0Vu6LOF0K2HLG%2FcZLs%2BZgQ7RJSxZNiFu2%2Fsfs%2FQZH8zptLE%2FO3SmrPU84uekmfW5DC3vY0SsRQJya7yMGHsOEdAB3eevggyWqOIxygxH%2Bpvt71GbTPYLAC5DXptDSzQugn%2FQilaeoRR37aQfDM4VBr9ErtZEjUnqSpw2EQ9MmgMO%2FDYBBM7apyasb71s6GzrUjbuWoz4d2nsog7JVB8G4ZdFG8HqAn1BCe7IhOs3c6B0qL3SstsHdafjIta5gw6cgpbQyLpZF%2BieuOBtpNMyO8GQDbDbTBFQba6lkuGbbbzK1CPHFN1dzqxFgCyzowtwofJnPzRnOrYNp2bnVygIH3ObdqDsDNePOTb6Xr74UtpKnC%2BrHECU7iQUk%2Fau%2BA3dbN7zXAAhrjsn6YYC%2Bir0DCzozfAcibjd%2B0qowiZFRWFiGk1zaGBwg9BmlHcdtzELX0%2FhBVv688NXqT7mW1wpajXLrj2tPlodVci8WDNbvV0p18Gvqo%2Fc9nXX%2Bi%2FqX%2FCPDZfYXoGo%2F1FabZtq%2FodQhqNk6zOwHZuWOqNRhtxkufwh2N%2BdKYPs1cQ3RULFuYVNXMhJIWGHqnHYc8u6zAd6Bo6jWjZctoKteE3AxNOKjo9LUjmBcanGlbg9NrEBr2H%2FPqKrjSEZ%2Bw18EGPGc%2Bvt8YZle89DqRJ17zhI59oL0QVLiyynV1t%2Bt2Gkd%2FS0KScTomoSAiJ9mhhA4fBoqjqX%2BClf7cUowR7E6BNQ4C65Bw5Xs7PrreRsTBcTxYfG1TO4ZuPtjqBt3G1ccpusyQCoSH6s%2FrmnYU1JuJrPKFZYl9JCSQ4CuFLJy1H7hf0J7s2LtRY%2BE8i9R9hGPaqz0KlPRa1lckPJFKmEM%2FHAh5Yo%2Fg91VpjJ9x4qx5orZJDUzBDFqqQMmDZt%2FBhRxaWRiz2WRxowCJPrlKgOQirm8VomqpG0ZrEE%2BN%2BUx%2FupASlFfT1tydrI%2Fmbk%2Bv%2Fk5Ld%2BfA%2FjHVHpbbWbyLZoOqRkivG6Ez3P3WdisP8DaFhBvtVnkQoO62%2BCi2Ns64wNnntz4Sn%2B06K8xiTRpAXbeyYQi%2F7SK9OvihJb26c1Q%2BbrxGW3a52wRZBXDPdMN3KLNoiYNHEvvMjaNVliRJyKZU4S7wPVaQkJqO0U4y8EPKqdhPf6RLu6IInNB12TUfRRXbV%2B0ssG6lsbocdBwwaa31eTbTtHQ9QI1Mi%2F4smB%2FiRchluzZFWUjSDvkaHMPajKTeN8f5UQ3vzSrnqzqa1oFcYJXtnqyyKaZOO7LKhhzcGRlWwEYU8RaFFbGw%2FtmxYzvunQzqO%2Fb53hL9Qr%2BA%2FtLna8qr%2F42MzFXVGLPjFdr4wT67fUNCEqd%2BUaVKnIoGq6Bt3%2FKi4uiRcfUNfjHMSf44g4WrxDVkDxevTa%2B87D%2Bsn%2BwCKWIsNz2XJE8JBGGKIc2Zs2vWOGQoQcrFsbp6XleI4VnNGEUzGVF5CfvD6KIZnDAoKBN1su9nFQpwaeouraobDOHUU4QpNAqc88o51ll9hjHkiFdzUtzLT05TnnjN%2BnKH8kekgIgvEbcUn1%2F9tNRQpf1LWi01IqxMT5Mo7VdY2qHI4%2FRDap0OK9z4rpu1mY2Y06MJWEGGyZapXiweCdm7wHkO50wglL6PMFbVd%2Badg0ooyqchKCRDEpr81lxeClsEmVXJa44hWxMs2tkXBamFEfkoLgq8Ukt1uUyTuXCWM6sqw%2BtJupVZlJFgVijih6H5MDQfhubD0FzL0FDGG22NwsXNCK04n4iPRTiR8iCFk1imMPN0OX20cUodJa7ZkW0btNMaA0PqQ3SaxxzaJwBsvTrsyFLn%2Bq%2BiClmtYnybeIG89nTAQ88rDk4uiBeYurzUvNuxpPFOx5L56WtN57WdP5YUFTsfS0LNEtO0XY0m5ent96Sz5wvBKToLazpr5yz1pbWX7R68vtYWy6pGlT3b%2BRqrhmVVrbU9P36z6cDO87VdbKwtL%2Bo5eAjp9czCZTIgT1G%2BJ9U9n9ETVNeqhW6hCXpXXXlvnfCAl8L3fZr%2FVvKKl40ucXr8XoWWKsw8CF5GmGe195pVU6FnRPSvwSa0a2wqFiWbCi6vcSCRmkvZ45W4rO43%2FSBVUlGtOsyBykNTO2VVXk%2FQxGolUvHBraSw0paMvrkV5qEFt9VNGh%2FkyopbW56gOB5OV5njmy16BOccQXXxEvRTz3lT%2BKWX7Tg2ej2Xxvypz%2F1qS1brLX%2Bg1%2BNNYP%2B7L0%2FdsdGagemFwKpjNCaoWTlYs17XC9CoGZv2ztgVSRJLNY9vVLuUzQY1GfFpiRJHxYQEePgX)to demonstrate spring's layered structure.
![image](https://user-images.githubusercontent.com/4465723/130396516-fe4b4c41-c94f-4060-a934-8770b1704c9d.png)

* To integrate with kafka, user may use `spring-kafka`,`spring-integration-kafka`,`spring-cloud-stream-binder-kafka`. It all depends on the programming model user want to use. 

* In order to achieve this goal, we need to redesign our modules' dependency structure:
  1. We need to provide our implementation for each of the different spring programming model;
  2. We need to follow the dependency conventions between the different existing spring modules;
  
  Here is the graph about the expected relation between spring native and spring cloud for azure.
  
  * ![image](https://user-images.githubusercontent.com/4465723/130408501-3df54b1a-2624-4721-8839-355b355da7dd.png)



## Spring Cloud for Azure dependency Design

- This is the expected structure about spring cloud for azure modules. Check this [design doc](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Starter-design) for more info.
- ![image-20210823153930010](https://user-images.githubusercontent.com/4465723/130409119-92064fbd-b925-45ac-8681-bd47b34c5cfd.png)




# Design and TaskList
- Design module dependency to meet the goal(integrate azure service with spring's programing model )
    - [Spring-Cloud-Starter-design](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-Starter-design)
- [Design for spring-cloud-azure-core](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Cloud-for-Azure-Core-design) 
- Design for spring-cloud-azure-autoconfigure
- [Design for azure-spring-security](https://github.com/Azure/azure-sdk-for-java/wiki/Spring-Security-OAuth-2-for-Azure-design)
- Design for azure-spring-integration
- Design for azure-spring-data
- Modify existing module structures and dependencies
    - modify level1 modules' dependency
    - modify level2 modules' dependency

- Renaming all Modules
    - Renaming artifactId
    - Change versions
    - Doc the demonstrate the relationship between new and old modules
    - Maven relocation
- Unify doc: create a doc folder to place all readme files,changelogs,wikis,etc.
    - migrate all md files to doc folder
    - generate docs with github pages
- Support all data plane sdk
  - doc: Steps on how to add a data plane sdk
- Spring Cloud for Azure 4.0 Migration 
- Terminology to demonstrate basic concepts

# Post 4.0 GA

Couple issues should be applied after 4.0 GA since I don't think these should block the GA

* Merge dedicated test module back into the real functional modules
* Starter module should be as simple as possible, ideally pom file only