**NOTE:** It is strongly recommended that you read the [Introduction and terminology](https://github.com/gigya/microdot/wiki/Caching-Proxy-Introduction-and-terminology) page before reading this page.


## How do I start using the Caching Proxy?
In Microdot, in order to communicate with another service you request it's interface as a dependency-injected constructor argument. This allows Microdot to decide what implementation it provides for the given interface. Usually you'll get an instance of the Service Proxy that translates call to the interface into RPC calls to the remote service. But if the remote service has any methods that are cached, it will provide the Service Proxy wrapped in a Caching Proxy, so you get the benefits of memoization without significant changes to your code. So you don't have to change the way you get the instance of a service interface to start using the Caching Proxy, if the interface has methods marked with `[Cached]` then you're already using the Caching Proxy.

Any methods in your interface that satisfy all of the following conditions will have caching enabled:
* The method must have an asynchronous result, meaning it must return a `Task<T>`. If it returns the non-generic `Task` or any other type, it will not be memoized.
* Caching must not be disabled for the interface where the method is defined. It is possible to disable caching via configuration.

All methods that use caching have subtle changes to the way the data source is accessed called **call grouping** that may affect the way you observe outgoing calls to services, handling of exceptions, impact of delayed responses and more. Details of call grouping is explained in the appropriate section below.

If the call throws an exception, it won't be cached.

Example:
```csharp
public interface ICustomerService
{
    // This result of this method will be cached (if it didn't throw an exception)
    [Cached]
    Task<Customer> GetCustomer(long id);
}
```

## How can I specify the TTL, or disable caching altogether?

See the [[Configuring Service Discovery]] page for information about that.

## How do I know it's working?

If you've written your DTOs and interface correctly, when you service starts up or when the component that request the interface is initialized, you will see a message in the log that looks like this:</p>
     
```
INFO Caching has been enabled for an interface.. ConfigName=MyNamespace.ICoolService.CachingPolicy, IsSlidingTtl=False, Ttl=00:10:00
```    
This means that the interface specified above has at least one method that is cached and that someone requested an instance of that interface.

## Use outside Service Proxy

Despite being bundled in `Gigya.Microdot.ServiceProxy` NuGet (and having a similar name), the Caching Proxy is actually a completely separate and independent component that has no dependency on the Service Proxy. For service interfaces, the Service Proxy is wrapped in a Caching Proxy automatically, but you can manually wrap *any* interface and add caching to it (but remember, currently it can only cache async results). This may be useful for interfaces or components that access expensive resources (file system, databases, 3rd party online services, intense computation/hashing/encryption, etc).

> *Step-by-step instructions forthcoming*