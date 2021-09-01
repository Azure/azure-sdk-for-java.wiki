- [Spring Security for Azure](#spring-security-for-azure)
    * [1. OAuth 2](#1-oauth-2)
        + [1.1. Features and modules](#11-features-and-modules)
            - [1.1.1. Spring Security OAuth 2 features and modules](#111-spring-security-oauth-2-features-and-modules)
            - [1.1.2. Azure Spring Security OAuth 2 features and modules](#112-azure-spring-security-oauth-2-features-and-modules)
        + [1.2. Auto configuration](#12-auto-configuration)
            - [1.2.1. Spring Security OAuth 2 auto-configuration](#121-spring-security-oauth-2-auto-configuration)
            - [1.2.2. Azure Spring Security OAuth 2 auto-configuration](#122-azure-spring-security-oauth-2-auto-configuration)
    * [2. LDAP](#2-ldap)
    * [3. SAML2](#3-saml2)
    * [4. MFA](#4-mfa)

# Spring Security for Azure

[Spring Security] is a framework that provides authentication, authorization, and protection against common attacks.

Spring Security for Azure is aimed to provide [Azure Active Directory] (AAD)'s extra features that Spring Security not support natively.

## 1. OAuth 2

### 1.1. Features and modules

#### 1.1.1. Spring Security OAuth 2 features and modules

  The [OAuth 2.0 authorization framework] enables a third-party application to obtain limited access to an HTTP service.
  Spring Security OAuth 2 is the OAuth 2.0 related content in Spring Security framework.
  There are 4 related artifacts: 
 - spring-security-oauth2-core.jar contains core classes and interfaces that provide support for the OAuth 2.0 Authorization Framework and for OpenID Connect Core 1.0.
 - spring-security-oauth2-client.jar contains Spring Security’s client support for OAuth 2.0 Authorization Framework and OpenID Connect Core 1.0.
 - spring-security-oauth2-jose.jar contains Spring Security’s support for the JOSE (Javascript Object Signing and Encryption) framework. The JOSE framework is intended to provide a method to securely transfer claims between parties. It is built from a collection of specifications:
   - JSON Web Token (JWT)
   - JSON Web Signature (JWS)
   - JSON Web Encryption (JWE)
   - JSON Web Key (JWK)
 - spring-security-oauth2-resource-server.jar contains Spring Security’s support for OAuth 2.0 Resource Servers. It is used to protect APIs via OAuth 2.0 Bearer Tokens.

  Here is the dependency relationship of these artifacts. Solid line means [transitive-dependencies] and dashed line means [optional-dependencies]. 

  <img src="https://user-images.githubusercontent.com/13167207/131595270-3025f473-6f30-4eed-b3a0-cfb087ed9ec7.png" alt="Spring Security OAuth 2 dependency relationship" width="700"/>

  [Edit image: Spring Security OAuth 2 dependency relationship]

#### 1.1.2. Azure Spring Security OAuth 2 features and modules
  Azure Spring Security OAuth 2 is build on top of Spring Security OAuth 2. It provides these extra features:
 - [AAD's OAuth 2.0 On-Behalf-Of flow]
 - [AAD's role-based access control]
 - In [AAD's auth code grant], authorization_code's scope can cover multiple resources, but access_token's scopes must all be from a single resource, it's not supported in Spring Security OAuth 2.
 - [Conditional Access]

  To cover these features, we provide these artifacts:
 - azure-spring-security-web.jar 
   + [AADHandleConditionalAccessFilter.java] is used to implement Conditional Access.
 - azure-spring-security-oauth2-core.jar is used to put some common logics used in azure-spring-security-oauth2-xxx.
 - azure-spring-security-oauth2-client.jar
   + [AADOBOOAuth2AuthorizedClientProvider.java] is used to implement On-Behalf-Of flow. 
   + [AADAzureDelegatedOAuth2AuthorizedClientProvider.java] and [AADOAuth2AuthorizationCodeGrantRequestEntityConverter.java] are used to support [AAD's auth code grant] support different scope when request for authorization_code and access_eoken.
   + [AADOAuth2AuthorizationRequestResolver.java] is used to implement Conditional Access.
   + [AADOAuth2UserService.java] is used to support role based control.
 - azure-spring-security-oauth2-resource-server.jar is used to support more features for resource server. Now we have an issue ([#23546]) to investigate whether it can be deprecated.

  Here is the dependency relationship of these artifacts.

  <img src="https://user-images.githubusercontent.com/13167207/131595721-c91363e6-91c3-440a-8ee7-b2cfeec48d56.png" alt="Azure Spring Security OAuth 2 dependency relationship" width="1000"/>

  [Edit image: Azure Spring Security OAuth 2 dependency relationship]

### 1.2. Auto configuration

#### 1.2.1. Spring Security OAuth 2 auto-configuration
  To make Spring Security easier to use, Spring Boot provide 2 starters: spring-boot-starter-oauth2-client and spring-boot-starter-oauth2-resource-server.
  Here is the dependency relationship of the 2 starters:

  <img src="https://user-images.githubusercontent.com/13167207/131596027-476cb3ca-d3f5-4a43-9ce1-60d06f693758.png" alt="Spring Security OAuth 2 Starter dependency relationship" width="1000"/>

  [Edit image: Spring Security OAuth 2 Starter dependency relationship]

#### 1.2.2. Azure Spring Security OAuth 2 auto-configuration
  Similar to Spring Boot, we should provide 2 starters, too:

  <img src="https://user-images.githubusercontent.com/13167207/131596224-f34b71c9-a86b-475f-9687-b8aca14156c4.png" alt="Azure Spring Security OAuth 2 Starter dependency relationship" width="1000"/>

  [Edit image: Azure Spring Security OAuth 2 Starter dependency relationship]

## 2. LDAP

  It needs more investigation. Related issue: [#23669]

## 3. SAML2

  It needs more investigation. Related issue: [#23667]

## 4. MFA

It needs more investigation. Related issue: [#23668]




[Spring Security]: https://docs.spring.io/spring-security/site/docs/current/reference/html5/
[Azure Active Directory]:https://azure.microsoft.com/en-us/services/active-directory/#features
[OAuth 2.0 authorization framework]: https://datatracker.ietf.org/doc/html/rfc6749
[AAD's OAuth 2.0 On-Behalf-Of flow]: https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow
[AAD's role-based access control]: https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps
[AAD's auth code grant]: https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow#request-an-access-token-with-a-client_secret
[Conditional Access]: https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/overview
[AADHandleConditionalAccessFilter.java]: https://github.com/Azure/azure-sdk-for-java/blob/2279742b4d307573f369fb35c8eb936301b6b4a9/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapp/AADHandleConditionalAccessFilter.java#L53
[AADOBOOAuth2AuthorizedClientProvider.java]: https://github.com/Azure/azure-sdk-for-java/blob/2279742b4d307573f369fb35c8eb936301b6b4a9/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapi/AADOBOOAuth2AuthorizedClientProvider.java
[AADAzureDelegatedOAuth2AuthorizedClientProvider.java]: https://github.com/Azure/azure-sdk-for-java/blob/a3507ca530dbeea8e654ed82e313b018b0ec00d9/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapp/AADAzureDelegatedOAuth2AuthorizedClientProvider.java
[AADOAuth2AuthorizationCodeGrantRequestEntityConverter.java]: https://github.com/Azure/azure-sdk-for-java/blob/a3507ca530dbeea8e654ed82e313b018b0ec00d9/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapp/AADOAuth2AuthorizationCodeGrantRequestEntityConverter.java
[AADOAuth2AuthorizationRequestResolver.java]: https://github.com/Azure/azure-sdk-for-java/blob/a3507ca530dbeea8e654ed82e313b018b0ec00d9/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapp/AADOAuth2AuthorizationRequestResolver.java
[AADOAuth2UserService.java]:https://github.com/Azure/azure-sdk-for-java/blob/190462f8c86b8d13cfb11206222d27d1191dd220/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad/webapp/AADOAuth2UserService.java
[#23546]: https://github.com/Azure/azure-sdk-for-java/issues/23546
[#23669]: https://github.com/Azure/azure-sdk-for-java/issues/23669
[#23668]: https://github.com/Azure/azure-sdk-for-java/issues/23668
[#23667]: https://github.com/Azure/azure-sdk-for-java/issues/23667
[transitive-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#transitive-dependencies
[optional-dependencies]: https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html#optional-dependencies
[Edit image: Spring Security OAuth 2 dependency relationship]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuc3ByaW5nLXNlY3VyaXR5LWNvcmUgLS0-IHNwcmluZy1zZWN1cml0eS1jcnlwdG9cbnNwcmluZy1zZWN1cml0eS13ZWIgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNvcmUgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2UgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2UgLS0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZVxuc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnQgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLXNlY3VyaXR5LXdlYlxuc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnQgLS4tPiBzcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2VcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyIC0tPiBzcHJpbmctc2VjdXJpdHktd2ViXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLi0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItam9zZVxuc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZVxuc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5cbiUlPT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT1cbmNsYXNzRGVmIGdyZWVuICBmaWxsOiMwRjBcbmNsYXNzRGVmIGJsdWUgICBmaWxsOiMwRkZcbmNsYXNzRGVmIHllbGxvdyBmaWxsOiNGRjBcblxuY2xhc3Mgc3ByaW5nLXNlY3VyaXR5LWNyeXB0byxzcHJpbmctc2VjdXJpdHktY29yZSxzcHJpbmctc2VjdXJpdHktd2ViLHNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZSxzcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2Usc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnQsc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgZ3JlZW5cblxuXG4iLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit image: Azure Spring Security OAuth 2 dependency relationship]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLXNlY3VyaXR5LXdlYiAtLT4gc3ByaW5nLXNlY3VyaXR5LXdlYlxuYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlIC0tPiBzcHJpbmctc2VjdXJpdHktb2F1dGgyLWNvcmVcbmF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50IC0tLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnRcbmF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50IC0tPiBhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNvcmVcbmF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50IC0tPiBhenVyZS1zcHJpbmctc2VjdXJpdHktd2ViXG5henVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLS0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyXG5henVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5henVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LXdlYlxuXG4lJT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09XG5jbGFzc0RlZiBncmVlbiAgZmlsbDojMEYwXG5jbGFzc0RlZiBibHVlICAgZmlsbDojMEZGXG5jbGFzc0RlZiB5ZWxsb3cgZmlsbDojRkYwXG5cbmNsYXNzIHNwcmluZy1zZWN1cml0eS13ZWIsc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlLHNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50LHNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyIGdyZWVuXG5jbGFzcyBhenVyZS1zcHJpbmctc2VjdXJpdHktd2ViLGF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZSxhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCxhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciBibHVlXG4iLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit image: Spring Security OAuth 2 Starter dependency relationship]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuc3ByaW5nLWJvb3QtYXV0b2NvbmZpZ3VyZSAtLi0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50XG5zcHJpbmctYm9vdC1hdXRvY29uZmlndXJlIC0uLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1qb3NlXG5zcHJpbmctYm9vdC1hdXRvY29uZmlndXJlIC0uLT4gc3ByaW5nLXNlY3VyaXR5LWNvbmZpZ1xuc3ByaW5nLWJvb3QtYXV0b2NvbmZpZ3VyZSAtLi0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyXG5zcHJpbmctYm9vdC1zdGFydGVyIC0tPiBzcHJpbmctYm9vdC1hdXRvY29uZmlndXJlXG5zcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1jbGllbnQgLS0tLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbnNwcmluZy1ib290LXN0YXJ0ZXItb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1qb3NlXG5zcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1jbGllbnQgLS0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50XG5zcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1jbGllbnQgLS0-IHNwcmluZy1zZWN1cml0eS1jb25maWdcbnNwcmluZy1ib290LXN0YXJ0ZXItb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLWJvb3Qtc3RhcnRlclxuc3ByaW5nLWJvb3Qtc3RhcnRlci1vYXV0aDItcmVzb3VyY2Utc2VydmVyIC0tPiBzcHJpbmctYm9vdC1zdGFydGVyXG5zcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS0-IHNwcmluZy1zZWN1cml0eS1jb25maWdcbnNwcmluZy1ib290LXN0YXJ0ZXItb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXJcbnNwcmluZy1ib290LXN0YXJ0ZXItb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1qb3NlXG5zcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS0-IHNwcmluZy1zZWN1cml0eS1jb3JlXG5cbmNsYXNzRGVmIGdyZWVuICBmaWxsOiMwRjBcbmNsYXNzRGVmIGJsdWUgICBmaWxsOiMwRkZcbmNsYXNzRGVmIHllbGxvdyBmaWxsOiNGRjBcblxuXG5cbmNsYXNzIHNwcmluZy1zZWN1cml0eS1jb3JlLHNwcmluZy1zZWN1cml0eS1vYXV0aDItam9zZSxzcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCxzcHJpbmctc2VjdXJpdHktY29uZmlnLHNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyLHNwcmluZy1ib290LWF1dG9jb25maWd1cmUsc3ByaW5nLWJvb3Qtc3RhcnRlcixzcHJpbmctYm9vdC1zdGFydGVyLW9hdXRoMi1jbGllbnQsc3ByaW5nLWJvb3Qtc3RhcnRlci1vYXV0aDItcmVzb3VyY2Utc2VydmVyIGdyZWVuXG4iLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ
[Edit image: Azure Spring Security OAuth 2 Starter dependency relationship]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuYXp1cmUtc3ByaW5nLWNsb3VkLWF1dG9jb25maWd1cmUgLS4tPiBhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudFxuYXp1cmUtc3ByaW5nLWNsb3VkLWF1dG9jb25maWd1cmUgLS4tPiBhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNvcmVcbmF6dXJlLXNwcmluZy1jbG91ZC1hdXRvY29uZmlndXJlIC0uLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXJcbmF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyIC0tPiBhenVyZS1zcHJpbmctY2xvdWQtYXV0b2NvbmZpZ3VyZVxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItb2F1dGgyLWNsaWVudCAtLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnRcbmF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyLW9hdXRoMi1jbGllbnQgLS0tLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5henVyZS1zcHJpbmctY2xvdWQtc3RhcnRlci1vYXV0aDItY2xpZW50IC0tPiBhenVyZS1zcHJpbmctY2xvdWQtc3RhcnRlclxuYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXItb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gYXp1cmUtc3ByaW5nLWNsb3VkLXN0YXJ0ZXJcbmF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyLW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS0tLT4gYXp1cmUtc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5henVyZS1zcHJpbmctY2xvdWQtc3RhcnRlci1vYXV0aDItcmVzb3VyY2Utc2VydmVyIC0tLS0-IGF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyXG5cbmNsYXNzRGVmIGdyZWVuICBmaWxsOiMwRjBcbmNsYXNzRGVmIGJsdWUgICBmaWxsOiMwRkZcbmNsYXNzRGVmIHllbGxvdyBmaWxsOiNGRjBcbmNsYXNzIGF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50LGF6dXJlLXNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZSxhenVyZS1zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlcixhenVyZS1zcHJpbmctY2xvdWQtYXV0b2NvbmZpZ3VyZSxhenVyZS1zcHJpbmctY2xvdWQtc3RhcnRlcixhenVyZS1zcHJpbmctY2xvdWQtc3RhcnRlci1vYXV0aDItY2xpZW50LGF6dXJlLXNwcmluZy1jbG91ZC1zdGFydGVyLW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgYmx1ZVxuXG4iLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ

