# Asynchronous calls

## RxJava observables

One way of working asynchronously with the SDK is to integrate with RxJava. 

```java
Observable<VirtualMachine> vmObservable = vmCreatable.createAsync();
```

This is also how we handle the resource creations under the hood. Imagine creating a virtual machine, the creation of a disk and the creation of a virtual network are parallelized using RxJava.

The observables we return are cold observables constructed from raw Retrofit observables. They don't start executing unless it is being subscribed.

## ListenableFuture

The other way of working asynchronously with the SDK is to use the Future.

```java
ServiceCall<VirtualMachine> vmFuture = vmCreatable.createAsync(null);
```

`ServiceCall` is an internal type that implements Guava's `ListenableFuture`. This createAsync() overload aslo access an optional `ServiceCallback` which allows registration of success and failure actions.