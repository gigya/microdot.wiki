## Automatic Wrapping of Service Proxy
When you request the interface of a remote service via dependency injection and the interface contains cached methods, instead of directly getting an instance of the Service Proxy you will get it wrapped in a Caching Proxy. This means any call to the interface will first be handled by the Caching Proxy, which will provide a cached value if available, and if it's not it will call the Service Proxy and cache the result.

This functionality is provided when loading `ServiceProxyModule` into Ninject, which is loaded by `MicrodotModule` which in turn is loaded by `MicrodotServiceHost` and `MicrodotOrleansServiceHost` base-classes which you extended into your own hosting classes.

## Cache Key Generation
The idea behind [[transparent proxies|Caching Proxy: Introduction and Terminology#transparent proxy]] is that they add a caching layer without requiring code changes. That means they are responsible for generating the cache key using only the intercepted method call. The cache key must be unique for any given method and arguments, so that a change the method or in any argument produces a different cache key.

The Caching Proxy generates the cache key in the following pattern:

```csharp
$"{TypeName}.{MethodName}({string.Join(",", ParameterTypes)}#{GetArgumentHash(args)})
```

Where `GetArgumentHash` creates converts all the arguments in an array to JSON, calculates the SHA1 hash of it and converts the hash to a Base64 string. So for example, a call to the following method:

```csharp
void Task SaveUser(string name, int age);
```

With the arguments `["Alice", 42]` will produce the following cache key:

```csharp
"ICustomerService.SaveUser(string,int)#lfqfcjjeyjOD5bMtKjtJ3wKTEIs="
```

## Time-to-live (TTL)
## Soft Invalidations
### Background Refresh
## Revocation
## Metrics