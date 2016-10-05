# Authentication

## Context
Being authenticated to Azure requires the following information:
- **Credential** - This can be a username / password combination, or a service principal. 
- **Tenant** - This is usually the email address domain registered for the subscription. E.g., contoso.com. There's also a UUID associated with each tenant.
- **Environment** - There are 4 pre-defined Azure environments as of today, public cloud, China cloud, US government cloud, and German cloud. Azure stacks also have their own environments.

After providing these information you will be able to see your subscriptions. By selecting a subscription, you will have full access to Azure Resource Manager.

## Authenticate using a file
The arguably easiest way of getting authenticated to Azure through Java SDK is to create an authentication file. The tutorial can be found here: https://github.com/Azure/azure-sdk-for-java/blob/master/AUTH.md.

## Authenticate using a service principal
If you are not file type of a person, you can create an `ApplicationTokenCredentials` using the same information.
```java
ApplicationTokenCredentials credentials = new ApplicationTokenCredentials(
    "<client-id>",
    "contoso.com",
    "<client-secret>",
    AzureEnvironment.Azure);
Azure.Authenticated azureAuth = Azure.authenticate(credentials);
// blocking call
Azure azure = azureAuth.withDefaultSubscription();
// non-blocking
Azure azure2 = azureAuth.withSubscription("<subscription-id>");
```

## Authenticate using a username / password combination
Authenticating with a username / password combination is not recommended because it's generally a bad idea storing password info either on disk or memory. Also, 2-factor auth enabled user accounts are supported at this moment.
```java
UserTokenCredentials creds = new UserTokenCredentials(
    "<client-id>",
    "contoso.com",
    "<username>@contoso.com",
    "<password>",
    AzureEnvironment.Azure);
Azure.Authenticated azureAuth = Azure.authenticate(creds);
```