- [1. Background](#1-background)
    * [1.1. Current Problems](#11-current-problems)
        + [1.1.1 Current implementation not follow Single responsibility principle](#111-current-implementation-not-follow-single-responsibility-principle)
        + [1.1.2 Provided some features that Azure AD does not suggest to use.](#112-provided-some-features-that-azure-ad-does-not-suggest-to-use)
        + [1.1.3 Implement functions that already implemented by open-source libraries.](#113-implement-functions-that-already-implemented-by-open-source-libraries)
        + [1.1.4 Can not work together with other OAuth 2 authorization server.](#114-can-not-work-together-with-other-oauth-2-authorization-server)
        + [1.1.5 Provide many configuration items that is not Azure AD specific.](#115-provide-many-configuration-items-that-is-not-azure-ad-specific)
        + [1.1.6 Define some concept that is not necessary but may make customer confused.](#116-define-some-concept-that-is-not-necessary-but-may-make-customer-confused)
- [2. Goal](#2-goal)
- [3. Supported authentication protocols](#3-supported-authentication-protocols)
    * [3.1. OAuth 2](#31-oauth-2)
        + [3.1.1. Features and modules](#311-features-and-modules)
            - [3.1.1.1. Spring Security OAuth 2 features and modules](#3111-spring-security-oauth-2-features-and-modules)
            - [3.1.1.2. Spring Security Azure OAuth 2 features and modules](#3112-spring-security-azure-oauth-2-features-and-modules)
    * [3.2. LDAP](#32-ldap)
    * [3.3. SAML2](#33-saml2)
- [4. Other features](#4-other-features)
    * [4.1. MFA](#41-mfa)


# 1. Background

## 1.1. Current Problems

### 1.1.1 Current implementation not follow Single responsibility principle
In current implementation([azure-spring-boot:3.8.0]), We provide some Azure AD related features
on top of spring-security, but related code is put in azure-spring-boot. This will cause problem:
users can not use these features when they not use spring-boot, only use spring-security. To fix
this problem, we should create a new project: **Spring Security for Azure**. 

### 1.1.2 Provided some features that Azure AD does not suggest to use.
1. group-name based access control. Discussed with AAD developers, they think that group-name should
   not be used to authorize, because group-name can be changed in Azure AD. 
2. group-id based access control. group-id is not human understandable when develop web-application. 
3. [ID tokens should not be used for authorization purposes]. Current AADOAuth2UserService use
   ID token to create SimpleGrantedAuthority. We should use access token instead of ID token.
4. Role based access control should only exist in resource server, not exist in web application.

### 1.1.3 Implement functions that already implemented by open-source libraries.
1. AADAuthenticationFilter and AADAppRoleStatelessAuthenticationFilter. 
   The filter implementation was first add in [Azure AD Integration].
   It's on 2017-08-07. At that time, there is no [spring-security-oauth2-resource-server].
   Now spring-security-oauth2-resource-server has provided resource-server feature, we should delete our
   resource-server implementation.
   
### 1.1.4 Can not work together with other OAuth 2 authorization server.
1. In some scenario, customer want to use multiple OAuth2 Provider, multiple OAuth2 Provider can not
   be achieved because of current implementation of AADClientRegistrationRepository. (Here is 
   [question in stackoverflow about using Azure and Google]). When we develop 
   AADClientRegistrationRepository, we did not consider this requirement.
   
### 1.1.5 Provide many configuration items that is not Azure AD specific.
For the features provided by azure-spring-boot-starter-active-directory and
azure-spring-boot-starter-active-directory-b2c, most of them is not Azure AD specific, customer
can achieve these feature by spring-security related module directly.

1. All **azure-spring-boot-starter-active-directory-directory-b2c** features can be achieved by
**spring-security-oauth2-client** and **spring-security-oauth2-resource-server**. Here are all the
features:

 - Resource server
   + Validate JWT signature.
   + Validate audience.
   + Authorize by scopes.
   + Authorize by AppRoles.
   + Multi tenant.
 - Web application
   + Login / Logout
   + Authenticate by client-credential
   + Authorize by scopes
   + Add additional parameter in authorization code flow. 
   
If we delete these features, **azure-spring-boot-starter-active-directory-directory-b2c** 
will not provide other features, **azure-spring-boot-starter-active-directory-directory-b2c** can 
be deprecated.

2. Most features of **azure-spring-boot-starter-active-directory** can be achieved by Spring Security
framework natively, too. Here is the feature list:
  - Resource server
    + Validate JWT signature.
    + Validate audience.
    + Authorize by scopes.
    + Authorize by AppRoles.
    + Multi tenant.
  - Web application
    + Login / Logout
    + Login / Logout
    + Authenticate by client-credential
    + Authorize by scopes
    + Add additional parameter in authorization code flow.

If we delete these features, **azure-spring-boot-starter-active-directory-directory** will only 
provide a few features (we will discuss later),
**azure-spring-boot-starter-active-directory-directory** can be deprecated. Those few features can 
put into a new artifact: **spring-security-azure-oauth2-client**(we will discuss later).

### 1.1.6 Define some concept that is not necessary but may make customer confused.
Here are related configuration items:
1. azure.activedirectory.authorization-clients.{client-name}.on-demand
2. azure.activedirectory.application-type

Actually, customer can achieve same feature with much more simple way: Configure **WebSecurityConfigurerAdapter** by themselves.

# 2. Goal

 - Make all Azure Active Directory's features can be used in Spring Security context. 
 - Each artifact has a single responsibility.
 - Only provide Azure AD specific features in our artifact.
 - Make Spring Security can work well with Azure.

# 3. Supported authentication protocols

## 3.1. OAuth 2

### 3.1.1. Features and modules

#### 3.1.1.1. Spring Security OAuth 2 features and modules

  The [OAuth 2.0 authorization framework] enables a third-party application to obtain limited access to an HTTP service.
  Spring Security OAuth 2 is the OAuth 2.0 related content in Spring Security framework.
  There are 4 related artifacts: 
 - **spring-security-oauth2-core.jar** contains core classes and interfaces that provide support for the OAuth 2.0 Authorization Framework and for OpenID Connect Core 1.0.
 - **spring-security-oauth2-client.jar** contains Spring Security’s client support for OAuth 2.0 Authorization Framework and OpenID Connect Core 1.0.
 - **spring-security-oauth2-jose.jar** contains Spring Security’s support for the JOSE (Javascript Object Signing and Encryption) framework. The JOSE framework is intended to provide a method to securely transfer claims between parties. It is built from a collection of specifications:
   - JSON Web Token (JWT)
   - JSON Web Signature (JWS)
   - JSON Web Encryption (JWE)
   - JSON Web Key (JWK)
 - **spring-security-oauth2-resource-server.jar** contains Spring Security’s support for OAuth 2.0 Resource Servers. It is used to protect APIs via OAuth 2.0 Bearer Tokens.

  Here is the dependency relationship of these artifacts. Solid line means [transitive-dependencies] and dashed line means [optional-dependencies]. 

  <img src="https://user-images.githubusercontent.com/13167207/131595270-3025f473-6f30-4eed-b3a0-cfb087ed9ec7.png" alt="Spring Security OAuth 2 dependency relationship" width="700"/>

  [Edit image: Spring Security OAuth 2 dependency relationship]

#### 3.1.1.2. Spring Security Azure OAuth 2 features and modules
  Spring Security Azure OAuth 2 is build on top of Spring Security OAuth 2. It provides these extra features:
 - [On-Behalf-Of flow]
   * [AADOBOOAuth2AuthorizedClientProvider.java] (also a part of Conditional Access feature)
 - Consent scopes that from multiple resource server. In [AAD's auth code grant], authorization_code's scope can cover multiple resources, but access_token's scopes must all be from a single resource, it's not supported in Spring Security OAuth 2.
   * [AADAzureDelegatedOAuth2AuthorizedClientProvider.java] 
   * [AADOAuth2AuthorizationCodeGrantRequestEntityConverter.java]
 - [Conditional Access]
   * [AADHandleConditionalAccessFilter.java]
   * [AADOAuth2AuthorizationRequestResolver.java]

All these classes can put into a new artifact: **spring-security-azure-oauth2-client.jar**

Here is the dependency relationship of these artifacts.

  <img src="https://user-images.githubusercontent.com/13167207/135426911-10539a90-4a04-43a2-b9c4-e2ce7c9d22cb.png" alt="Spring Security Azure OAuth 2 dependency relationship" width="1000"/>

  [Edit image: Spring Security Azure OAuth 2 dependency relationship]


## 3.2. LDAP

  It needs more investigation. Related issue: [#23669]

## 3.3. SAML2

  It needs more investigation. Related issue: [#23667]

# 4. Other features

## 4.1. MFA

It needs more investigation. Related issue: [#23668]


[ID tokens should not be used for authorization purposes]: https://docs.microsoft.com/en-us/azure/active-directory/develop/id-tokens
[question in stackoverflow about using Azure and Google]: https://stackoverflow.com/questions/68023723/how-do-i-configure-a-single-page-google-and-azure-oauth2-login-in-spring-boot-an
[spring-security-oauth2-resource-server]: https://repo1.maven.org/maven2/org/springframework/security/spring-security-oauth2-resource-server/
[Azure AD Integration]: https://github.com/microsoft/azure-spring-boot/pull/97
[azure-spring-boot:3.8.0]: https://github.com/Azure/azure-sdk-for-java/tree/azure-spring-boot_3.8.0/sdk/spring/azure-spring-boot/src/main/java/com/azure/spring/aad
[Spring Security]: https://docs.spring.io/spring-security/site/docs/current/reference/html5/
[Azure Active Directory]:https://azure.microsoft.com/en-us/services/active-directory/#features
[OAuth 2.0 authorization framework]: https://datatracker.ietf.org/doc/html/rfc6749
[On-Behalf-Of flow]: https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow
[Role-based access control]: https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps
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
[Edit image: Spring Security Azure OAuth 2 dependency relationship]: https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ3JhcGggVERcblxuc3ViZ3JhcGggc3ByaW5nLXNlY3VyaXR5XG5zcHJpbmctc2VjdXJpdHktY29yZSAtLT4gc3ByaW5nLXNlY3VyaXR5LWNyeXB0b1xuc3ByaW5nLXNlY3VyaXR5LXdlYiAtLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZSAtLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItam9zZSAtLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItam9zZSAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50IC0tPiBzcHJpbmctc2VjdXJpdHktb2F1dGgyLWNvcmVcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItY2xpZW50IC0uLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1qb3NlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLWNsaWVudCAtLT4gc3ByaW5nLXNlY3VyaXR5LXdlYlxuc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgLS4tPiBzcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2VcbnNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyIC0tPiBzcHJpbmctc2VjdXJpdHktd2ViXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jb3JlXG5zcHJpbmctc2VjdXJpdHktb2F1dGgyLXJlc291cmNlLXNlcnZlciAtLT4gc3ByaW5nLXNlY3VyaXR5LWNvcmVcbmVuZFxuXG5zdWJncmFwaCBzcHJpbmctc2VjdXJpdHktYXp1cmVcbnNwcmluZy1zZWN1cml0eS1henVyZS1vYXV0aDItY2xpZW50IC0tLT4gc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnRcbnNwcmluZy1zZWN1cml0eS1henVyZS1vYXV0aDItY2xpZW50IC0uT24gQmVoYWxmIE9mLi0-IHNwcmluZy1zZWN1cml0eS1vYXV0aDItcmVzb3VyY2Utc2VydmVyXG5zcHJpbmctc2VjdXJpdHktYXp1cmUtb2F1dGgyLWNsaWVudCAtLS0-IHNwcmluZy1zZWN1cml0eS13ZWJcbmVuZFxuXG5cbiUlPT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT09PT1cbmNsYXNzRGVmIGdyZWVuICBmaWxsOiMwRjBcbmNsYXNzRGVmIGJsdWUgICBmaWxsOiMwRkZcbmNsYXNzRGVmIHllbGxvdyBmaWxsOiNGRjBcblxuY2xhc3Mgc3ByaW5nLXNlY3VyaXR5LWNyeXB0byxzcHJpbmctc2VjdXJpdHktY29yZSxzcHJpbmctc2VjdXJpdHktd2ViLHNwcmluZy1zZWN1cml0eS1vYXV0aDItY29yZSxzcHJpbmctc2VjdXJpdHktb2F1dGgyLWpvc2Usc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1jbGllbnQsc3ByaW5nLXNlY3VyaXR5LW9hdXRoMi1yZXNvdXJjZS1zZXJ2ZXIgZ3JlZW5cbmNsYXNzIHNwcmluZy1zZWN1cml0eS1henVyZS1vYXV0aDItY2xpZW50IGJsdWVcblxuXG4iLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ

