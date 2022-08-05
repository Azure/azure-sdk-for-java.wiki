# Accessor Pattern

The [design principles](https://azure.github.io/azure-sdk/general_introduction.html) of Azure SDK for Java outline guidelines that require the APIs in client libraries to be consistent, approachable and backward compatible. So, we should only have public APIs that are needed by the user to interact with Azure services successfully. 

Java classes used only as service response types are read-only models as the users do not need to instantiate or update any properties in such models. So, it's recommended that such models do not include public setter methods. This can be extended to models that are read-write (i.e the models can be created/updated by the user and also be returned from the service) but some properties are read-only. 

## Problem

Not having the setter methods also prevents the client library from setting the property values from outside the class. Adding a setter method with package-private access will allow setting the properties from within the same package. However, all Azure SDK libraries split the client and models into separate packages. So, the client that generally creates the models will not be able to access these package-private setter methods. 

| **Modifier** | **Class** | **Package** | **Subclass** | **All** |
|:------------:|:---------:|:-----------:|:------------:|:-------:|
| public       | Y         | Y           | Y            | Y       |
| protected    | Y         | Y           | Y            | N       |
| no modifier  | Y         | Y           | N            | N       |
| private      | Y         | N           | N            | N       |


### Example

```java
package com.azure.group.service.models;

// read-only class that only has getter methods
public class FooModel {
    private String foo;
    private String bar;

    public String getFoo() {
        return foo;
    }

    public String getBar() {
        return bar;
    }
}
```


```java
package com.azure.group.service;

public final class FooClient {

    public FooModel getFoo() {

        // call Azure service
        ...

        FooModel result = new FooModel(); // note that this is in a different package

        // cannot set the properties of result as there are no visible setters from this package
        
        return result;
    }
}
```

## Solution

So, to overcome this limitation, we can use the accessor pattern as shown in the example below.

### Read-only Class 

```java
package com.azure.group.service.models;

public class FooModel {
    private String foo;
    private String bar;

    static {
        AccessorUtility.setFooModelAccessor(new AccessorUtility.FooModelAccessor() {

            @Override
            public FooModel setFooModelProperties(FooModel model, String foo, String bar) {
                model.foo = foo;
                model.bar = bar;
                return model;
            }
        });
    }

    public String getFoo() {
        return foo;
    }

    public String getBar() {
        return bar;
    }
}
```

### Class that wants to set the properties of a read-only class

```java
package com.azure.group.service;

public final class FooClient {

    public FooModel getFoo() {

        FooModel result = new FooModel();

        // no public setter methods available to set the property values in FooModel
        // Use the accessor to set the property values
        AccessorUtility.getFooModelAccessor()
                .setFooModelProperties(result, "fooResult", "barResult");
        
        return result;
    }
}
```

### Accessor class

```java
package com.azure.group.service.implementation;

public final class AccessorUtility {

    private static FooModelAccessor fooModelAccessor;
    
    private AccessorUtility() {
        // private ctor
    }

    public interface FooModelAccessor {
        FooModel setFooModelProperties(FooModel model, String foo, String bar);
    }

    public static void setFooModelAccessor(FooModelAccessor accessor) {
        fooModelAccessor = accessor;
    }
    public static FooModelAccessor getFooModelAccessor() {
        return fooModelAccessor;
    }
}

```

