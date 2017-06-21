![Stop](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Israeli_Stop_Sign.svg/240px-Israeli_Stop_Sign.svg.png)
<h1>
  <strong>Before you continue reading!</strong>
</h1>
<p>Are you aware of the dangers of cache poisoning? Do you understand the concept of memoization? Are you familiar with the subtle yet important difference between a cache key and a revoke key? Do you know in which situations you should use an absolute TTL and in which you should use a sliding TTL?</p>
<p>
  <strong>If you answered <em>no</em> to any of these question, please read the [Introduction and terminology](https://github.com/gigya/microdot/wiki/Caching-Proxy-Introduction-and-terminology)

  </strong>
  <strong> page before reading this page.</strong>
</p>
<hr/>
<p>
  <strong>
    <br/>
  </strong>
</p>
<p>
  <strong> </strong>
</p>
<h1>How do I start using the Caching Proxy?</h1>
<p>In version 2.0 of the Infrastructure we introduced support for Inversion of Control (IoC) via Dependency Injection (DI) in constructors. In Infrastructure 1.x you requested an instance of a service interface from the ServiceProxy class, while in Infrastructure 2.x you request the service interface by declaring it as a parameter in your constructor. This allows the Infrastructure to decide what implementation it provides for the given interface. In 2.0 we provided the Service Proxy as the implementation. Starting from 2.2 we provide the Service Proxy wrapped in a Caching Proxy, so you get the benefits of memoization without significant changes to your code. So you don't have to change the way you get the instance of a service interface to start using the Caching Proxy, if you're using Infrastructure 2.2 or above, you're already using the Caching Proxy.</p>
<p>
You do, however, have to make slight changes to your DTOs (data transfer objects) that you return from method in order for them to be memoized.</p>
<h1>Which methods will be considered for memoization?</h1>
<p>Any methods in your interface that satisfy all of the following conditions will have memoization enabled:</p>
<ul>
  <li>The method must have an asynchronous result, meaning it must return a <code>Task&lt;T&gt;</code>. If it returns the non-generic <code>Task</code> or any other type, it will not be memoized.</li>
  <li>The method's asynchronous result type, meaning the <code>T</code> in <code>Task&lt;T&gt;</code>, must be revocable (see definition below) or one of its implementation or concrete subclasses in the same assembly as it's defined must be revocable. Only revocable results are cached, and if there's no possible way the result can be revocable, then the method won't be memoized. In addition, the actual returned result must be revocable for that specific call to be revocable.</li>
  <li>The method's asynchronous result type cannot be a container type, such as arrays, IEnumerable&lt;T&gt;, IDictionary&lt;T&gt; or Nullable&lt;T&gt;. If you need support for those types of result, please request it from the infrastructure team.</li>
  <li>Caching must not be disabled for the interface where the method is defined. Currently, it is possible to disable caching for an interface via DynamicAppSettings (see appropriate section below).</li>
</ul>
<p>All methods that are considered for memoization, whether they are actually memoized or not, have subtle changes to the way the data source is accessed called <strong>call grouping</strong> that may affect the way you observe outgoing calls to services, handling of exceptions, impact of delayed responses and more. Details of call grouping is explained in the appropriate section below.</p>
<h1>Which method calls will <em>actually</em> be cached?</h1>
<p>A call to a method that is considered for memoization (as described above), and in addition:</p>
<ul>
  <li>The actual asynchronous result for that call is revocable. This means that while a method might be considered for memoization because one of the result's subtypes is revocable, some of them might not be revocable and if those are returned as the result, the method will not be cached.</li>
  <li>The method returned a result, and not an exception. Exceptions are never cached. (If you have a need for certain types of exception to be cached, please contact the infrastructure team)</li>
  <li>The method didn't return a <code>null</code> value. Null values are never cached as they aren't revocable (they can't produce a revoke key).</li>
</ul>
<h1>Which types are revocable?</h1>
<p>Any type that has at least one field or property that is decorated with the <strong>
    <code>KeyAttribute</code>
  </strong> (from <code>System.ComponentModel.DataAnnotations</code>). Members marked with that attribute are used to construct the revoke key of that entity. Since a revocation mechanism is not yet implemented, exactly which members are decorated has little impact. Here's an example of a simple revocable entity:</p>

```csharp
public class Customer
{
    [Key]
    public long Id { get; set; }

    public string Name { get; set; }
    public DateTime CustomerSince { get; set; }
    public bool IsPlatinumMember { get; set; }
}
```

<p>And here's an example of a method that will be memoized because it return the above revocable type:</p>

```csharp
public interface ICustomerService
{
    // This method will be memoized
    Task<Customer> GetCustomer(long id);
}
```
<h1>Can I use memoization without changing my existing DTOs or changing my interface?</h1>
<p>Yes, but you will have to add a new type to the same assembly as the existing DTO that you want to make revocable (and thus cacheable), which usually means your <code>.Interface</code> NuGet. To do that, inherit from your class and add the identifying members:</p>

```csharp
// This type not is revocable
public class Customer
{
    public string Name { get; set; }
    public DateTime CustomerSince { get; set; }
    public bool IsPlatinumMember { get; set; }
}
 
// This type is revocable
public class RevocableCustomer : Customer
{
    [Key]
    public long Id { get; set; }
}
 
public interface ICustomerService
{
   // This method will be memoized because it might return a RevocableCustomer
   Task<Customer> GetCustomer(long id);
}
```

<h1>What is call grouping and how does it affect me?</h1>
<p>If you ignore concurrency, when multiple consecutive calls occur the first one causes a cache miss and the rest are cache hits. All cache misses cause the data source to be contacted, and all cache hits don't.</p>
<p>But what happens if multiple concurrent calls are dispatched before the the result of any of them is returned? After the first call is dispatched, the Caching Proxy creates a <strong>call group</strong> for it, and the other concurrent calls will not go out to the data source, but instead join the existing call group and get the result from the data source that was contacted for that call group. Effectively several concurrent identical cache misses are batched into a group, and only one request will reach the data source.</p>
<p>This the advantage of making less requests to the data source and not having to deal with which of several (possibly different) results to put in the cache. On the other hand, it might cause you to observe the following (possibly undesirable) phenomena:</p>
<ul>
  <li>You make several concurrent requests for a call that you know hasn't been cached yet, but you only one outgoing call in fiddler.</li>
  <li>Several of your requests get the same exception, even though there was only one failure. That is because an exception that was returned for a call group is propagated to all members of that group.</li>
  <li>You make several concurrent requests for a call that doesn't return a revocable object, and so you don't expect call grouping to be applied to those calls. Unfortunately, we cannot determine if the result of the call will be revocable or not, and therefore we apply call grouping to all methods even when they are only considered for memoization. Avoid having a single method return revocable and non-revocable results - consider separating them into two methods instead of mixing results.</li>
</ul>
<p>In the example above, <code>GetCustomer()</code> will have call grouping applied to it even if it only returns <code>Customer</code>, because it <em>might</em> return <code>RevocableCustomer</code>.</p>
<h1>How can I specify the TTL, or disable caching altogether?</h1>

<p>Since there is no revocation mechanism at this point, configuring your TTLs is even more important. Please see the 
[Configuring caching options](!)  page for information about that.

# How do I know it's working?

If you've written your DTOs and interface correctly, when you service starts up or when the component that request the interface is initialized, you will see a message in the log that looks like this:</p>

     
```
INFO Caching has been enabled for an interface.. ConfigName=MyNamespace.ICoolService.CachingPolicy, IsSlidingTtl=False, Ttl=00:10:00
```    

<p>This means that the interface specified above has at least one method that is considered for memoization and that someone requested an instance of that interface. You will then see the first call for each method/argument combination reach the data source (Service Proxy), but additional calls won't:</p>

```
INFO ServiceProxy: Calling remote service.. remoteEndpoint=localhost, remoteMethodName=GetCustomer, remotePort=5555, remoteServiceName=ICustomerService
```


<p>All configuration of the Caching Proxy are currently done at the interface level, just like the Service Proxy. You can currently configure the following:</p>
<ul>
  <li>Enable or disable caching for the whole interface (true/false).</li>
  <li>Specify the TTL duration (in <code>TimeSpan</code> string format).</li>
  <li>Specify the TTL type (either absolute or sliding TTL).</li>
</ul>
<p>The configuration is placed under the same enclosing element as the Service Proxy configuration is placed, which is the full name of the interface. Under it, the configuration is placed inside an element called CachingPolicy (instead of the <code>RemoteHostSettings</code> element you're already familiar with). Here's an example:</p>

```xml
<configuration>
  <MyNamespace.Inteface.ICoolService>
    <CachingPolicy Enabled="true" Ttl="00:05:00" IsSlidingTtl="false" />
  </MyNamespace.Inteface.ICoolService>
</configuration>]]>
```

<p>The three attributes in the CachingPolicy element above correspond to the three items listed at the beginning of the page. The above configuration contains the default value for each configurable items, which you don't need to specify - so the above has no effect (versus no configuration) unless the values are changed.</p>
<p> </p>
<table>
  <tbody>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Default Value</th>
      <th colspan="1">Description</th>
    </tr>
    <tr>
      <td>
        Enabled
      </td>
      <td>
        bool
      </td>
      <td>true</td>
      <td colspan="1">Specifies whether caching is enabled for this interface. When changing this value when the service is running, or when the service starts up with the value as true, an <code>INFO</code> log message is written to indicate the state. When the value is <code>true</code>, it also specifies the value of the other configurable items. When disabling caching, all calls go directly to the data source and don't participate in call grouping. See the [How to use ](a) explanation about call grouping.</td>
    </tr>
    <tr>
      <td>
        Ttl
      </td>
      <td>
        TimeSpan
      </td>
      <td>
       00:05:00
      </td>
      <td colspan="1">Specifies the duration of the TTL in <code>TimeSpan.Parse()</code> format (default is 5 minutes). </td>
<tr>
      <td>
        IsSlidingTtl
      </td>
      <td>
        bool
      </td>
      <td>
        false
      </td>
      <td colspan="1">
        <span>Specifies the type of the TTL. False to specify an absolute TTL (default), or true to specify a sliding TTL. See the </span>
      </td>
    </tr>
  </tbody>
</table>

<p>Despite being bundled in the Service Proxy NuGet (and having a similar name), the Caching Proxy is actually a completely separate and independent component that has no dependency on the Service Proxy. For service interfaces, the Service Proxy is wrapped in a Caching Proxy automatically, but you can manually wrap <em>any</em> interface and add memoization to it (but remember, currently it can only memoize async results). This may be useful for interfaces like the Hades Client or components that access expensive resources (file system, databases, 3rd party online services, intense computation/hashing/encryption, etc).</p>
<p>Let's say you and an interface, <code>ISlowComponent</code> which you'd like to add memoization to. For that, instead of requesting <code>ISlowComponent</code>, request <code>CachingProxyProvider&lt;ISlowComponent&gt;</code>, and then simply use the <code>Proxy</code> property to get a wrapped instance. Let's see an example. It assumes you're using DI and that <code>ISlowComponent</code> is already setup up to be injected. Here's how your code would look like before making any modifications:</p>

```csharp
public class MyClass
{
	ISlowComponent Component { get; }

	public MyClass(ISlowComponent slowComponent)
	{
		Component = slowComponent;
	}
}

public interface ISlowComponent
{
	Task<Result> SlowlyCalculateItem(string data);
}

public class Result
{
	[Key]
	public long Id { get; set; }
	public string Answer { get; set; }
}
```

<p>The only thing you'd have to change is your constructor, to the following:</p>

```csharp
public MyClass(CachingProxyProvider<ISlowComponent> proxyProvider)
{
   component = proxyProvider.Proxy;
}
```
<p>And that's it, any calls to methods of the <code>Component</code> property will be memoized.</p>