The caching proxy is a component that improves performance by caching results of method calls, typically remote service calls. 

* Introduction and terminology explains the basics of caching, TTL, invalidation, revocation and explains all the terms used throughout the documentation of the Caching Proxy. It is crucial you read (or at least scan) this page before continuing to the next sections.
* How to use explains what you need to do in order to start using the Caching Proxy in your application.
* Configuring caching options details each configurable items, and how it looks in XML.
* Beyond Service Proxy explains how to use the Caching proxy with components other than the Service Proxy. Use it to cache any interface!
* Roadmap explains which features are already implemented, and which are planned for future releases.


<h1>What is caching?</h1>
<p>Caching allows frequently accessed data to be retrieved quickly, without having to request it from the original <strong>data source</strong> (e.g. remote service, database, or expensive computation). Instead of contacting the data source directly, you first try to retrieve it from the cache. If it's present in the cache (called a <strong>cache hit</strong>), you've managed to retrieve the required data while to avoiding the expensive call to the data source. If it isn't there (called a <strong>cache miss</strong>), you contact the data source and then store the result in the cache so that future attempts succeed.</p>
<h1>Cache key</h1>
<p>Each item in the cache is stored under identifier called the <strong>cache key</strong>. The cache key is also used to retrieve an item from the cache. A cache may only contain a single item for each key. You typically use a unique identifying property of the data cache key, so that you can retrieve it using only that identifier. So if your code needs customer with an ID of 12, you would use 12 as the cache key, and the customer data itself as the value that is stored. Although sometimes the cache key may be more complex to create, because you need to store different flavors of the same entity, so you might create a composite cache key that is made up of several properties of the data (usually one or more identifier plus discriminator properties that differentiate the various flavors). Whichever method of creating the cache key is used, it must be repeatable, consistent and stable. If generating the cache key for the an item produces different keys in two different occasion, then you won't be able to retrieve the item from the cache since you're unable to create the original cache key used to store it.</p>
<h1>Invalidation</h1>
<p>
  <strong>Cache invalidation</strong> is the process of removing entries from the cache. There are two types of cache invalidation, one is defined within the cache itself - rules that keep the cache tidy, healthy and manageable. Cache invalidation of that variety is called <strong>eviction</strong>. The other type is when a decision is made to remove an item, but the decision occurred outside of the cache, either by your code or by an external system. This type is called <strong>revocation</strong>. These two types of cache invalidation are explained below.</p>
<h2>Eviction</h2>
<p>After some time passes, cached data can become <strong style="line-height: 1.42857;">stale</strong>, which means it may represent old data that is no longer relevant and is different than what you'd get from the data source (data that is relevant is <strong style="line-height: 1.42857;">fresh</strong>). This can be caused by the data changing at the source (because of an action you or someone else performed), or it could be caused by an ephemeral nature of the data. The cache may also reach some limit imposed on it (e.g. a maximum number of items stored, or a maximum amount of memory consumed, i.e. when it's <strong style="line-height: 1.42857;">full</strong>) in which case you want to remove items from the cache in order make room for new items to be added. You typically want to remove <strong style="line-height: 1.42857;">cold data</strong>, which means that it is not frequently accessed (or at all), and therefore only wastes the limited amount of memory you have to store items (frequently accessed data, on the other hand, is called <strong style="line-height: 1.42857;">hot data</strong>).</p>
<p>Eviction is the process of removing items because they're stale or cold, or because the cache is full. To deal with stale data, you define an <strong style="line-height: 1.42857;">absolute TTL</strong> (time-to-live) on an item inserted into the cache, which tells the cache when the item should be automatically evicted (e.g. one hour after being added). This prevents data from becoming stale, since the data source will be periodically used to retrieve a fresh version of the data. To deal with cold data, you define a <strong style="line-height: 1.42857;">sliding TTL</strong>, which is similar to the absolute TTL but resets every time there's a cache hit. Thus, as long as a cache item is frequently accessed (i.e. stays hot), it will be kept in the cache. A cache item that is hot can also be stale because the frequent accesses keep it in the cache for too long, therefore it is desirable to have both a longer absolute TLL and a shorter sliding TTL.</p>
<p>Finally, when the cache is full you can either stop adding any new items to it (until some are evicted due being stale or cold), or you could forcefully evict hot and/or fresh data on the basis of either a simple <strong style="line-height: 1.42857;">FIFO</strong> (first-in-first-out) order, or a <strong style="line-height: 1.42857;">priority</strong> assigned to each item (when it was added to the cache), then evict items with the lowest priority first.</p>

>     <p>The Caching Proxy supports absolute and sliding TTL on a per-interface basis, but it doesn't support both types of TTL simultaneously. TTLs are configurable via <code>DynamicAppSettings</code>.</p>

<h2>Revocation</h2>
<p>Sometimes you know when an item in the cache becomes stale, regardless of the amount of time it has been in the cache. You might have performed an operation that should change that item's data, or receive an external notification that such a modification has occurred elsewhere. At this point you know that the item in the cache is stale, holds irrelevant data, and so you want to <strong>revoke</strong> it (to remove it immediately). Revoking an item means the items is in the cache only during the period of time that it's fresh, and it won't be removed prematurely based on an absolute TTL which is often an inaccurate approximation of when the item will turn stale. It also means that if an item turns stale before the absolute TTL, revocation will prevent it from remaining in the cache even if the absolute TTL hasn't expired. This leads to a better utilization of the cache, reduced frequency of contacting the data source, and minimization of serving stale data from the cache. It makes an absolute TTL unnecessary since revocation handles staleness precisely and effectively. The downside is that revocation mechanisms are complicated and error prone, and this is the reason that for safety reasons, a generous absolute TTL is used even when there's a revocation system is in place, in case a revoke is missed for any reason.</p>

>     <p>Currently, a revocation system is planned for the caching proxy, but not yet implemented.</p>

<h1>Revoke key</h1>
<p>While a cache key provides a way to retrieve a certain piece of data from the cache, the <strong>revoke key</strong> allows revoking one or more items from the cache. In the simple case, the cache key and revoke key are one and the same. If the cache key uniquely identifies an item in the cache then the same key could be used to remove it. If you store user data in the cache, when a user changes his shipping address, you could use the cache key (e.g. user ID) as the revoke key to remove the outdated user from your cache. However, if you hold product orders in your cache which contain the customer's shipping address, when the customer updates his shipping address you must revoke each and every one of his unfulfilled orders, so that when those orders are dispatched, they are shipped to the newly updated address. In this case, the cache key was the order ID, but the revoke key was the user ID.</p>
<p>Like in the example illustrated above, even though you can only have one item in the cache with a given cache key, you can have several items with the same revoke key. This is further complicated by the need to have <strong>multi-level revokes</strong>. If one cached entity affects other cached entities, which in turn affect other cached entities, then revoking a single entity can cause a whole collection (or tree) of entities to be revokes because of these relationships. There are two main ways of achieving multi-level revokes: <strong>cascading revokes</strong> and <strong>revoke key accumulation</strong>.</p>
<h2>Cascading revokes</h2>
<p>In this method, each cache item in the cache is associated with a revoke key that represent the entity it depends on. When a revoke notification is received for a certain revoke key the item is revoked, but in addition a revoke notification is issued for that item's identity. This new notification may cause additional items to be revoked and additional notifications to be dispatched, and so forth. The advantages of this method is a simple data structure where each item only holds the revoke key of its parent. The disadvantages are that for a given item in a tree that needs to be revokes, some number of revocation phases must be completed until the item receives its own revocation notice. This causes revocation latency (high the further down the item is in the tree), high traffic (many notifications are generated accross phases), and fragility (if any of the phases fail to send a notification for any reason, all the items depending on that notification will fail to revoke).</p>
<h2>Revoke key accumulation</h2>
<p>A cached entity can be revoked not only its direct parent entity is revokes, but when any entity in it's hierarchy is revoked. This is done by accumulating and storing all of the revoke keys in its hierarchy for each item in the cache. When a notification of any single revoke key in the accumulated list is received, the entity will be revoked. The advantages are low-latency (each entity is revoked in response to the original revoke notification), low traffic (only a single revocation message is sent), and durability (each revocation is not inter-dependent on other revocations succeeding). The disadvantages are a more complex data structure (that also consumes more memory) and high coupling (revocation of any entity is dependent on the availability of revocation notifications for all of its hierarchy).</p>

    <p> The Caching Proxy will use Revoke key accumulation when a revocation system will be implemented for it.</p>

<h1>Usage patterns</h1>
<p>There are two main ways to use a cache from your code - explicitly or implicitly. Explicitly use mean changing your code to incorporate a cache. Implicit use means caching is added without changing your code.</p>
<h2>Explicit use</h2>
<p>Explicit use of a cache entails using some component that provides the features described above. The simplest class to use is a <code>
    <a href="https://msdn.microsoft.com/en-us/library/dd287191.aspx">ConcurrentDictionary&lt;TKey, TValue&gt;</a>
  </code> as it provides the basic need to store and retrieve items by their cache keys, but that's about it. It has no way to deal with stale/cold data, memory limits or revocation.</p>
<p>The <a href="https://msdn.microsoft.com/en-us/library/system.runtime.caching.memorycache.aspx">
    <code>MemoryCache</code> </a>class introduced in version 4.0 of the .NET Framework provides a more complete set of features. It supports both absolute and sliding TTL (but not both for the same item), limiting the cache memory footprint (including eviction priorities), revocation mechanisms with built-in support for automatic revocation notification from the file system and from SQL Server, and the ability to extend it to any revocation source (with support for cascading revokes). It is configurable through <code>app.config</code>.</p>
<p>Another such component is our in-house <a href="http://build1:8090/Infrastructure/html/26901057-0941-b1a3-90b8-83ec0d3d92ab.htm">
    <code>AsyncStorage</code> </a>class (or the <code>Storage</code> class in the legacy project), which provides a multi-level cache (where some levels can be external and distributed) with both absolute and sliding TTL (and combined), transparent retrieval from the data source (in case the item is not in the cache) and distributed and cross-machine reliable revocation system (with support for cascading revokes). It is configurable through <code>DynamicAppSettings</code>.</p>
<p>All of these are examples of explicit caches. You add must add code to create the cache, create the cache key and the revoke key, add the item and keys to the cache, retrieve items from cache, remove items from it (in certain cases), and provide code to facilitate it to access your own data sources. You are aware you're using a cache, and your code reflects it. This is the most common use of caches, it's easy to understand and use, but also error prone. If you don't construct the keys correctly, if you forget to remove a cache item, if you access the data source directly for some reason, it will lead to either an under-performing application or an outright incorrect one.</p>

    <p>Internally, the Caching Proxy uses a <code>MemoryCache</code> to store data. Nevertheless, it is not used explicitly.</p>

<h2>Implicit use</h2>
<p>Implicit use of caches doesn't entail modification of your code, or even being aware that a cache is used. A cache is automatically inserted between you and the data source without any doing on your part, providing performance gains without introducing additional complexity in your application. A common example of that is the file-system cache. When requesting a file residing on a storage device (e.g. hard drive), the operating system will automatically cache the data it read from the device, and the next time your application requests the same file, it will be returned from the cache. The existence or absence of the cache doesn't affect the semantics or functionality of your application, only its performance.</p>
<h1>Memoization</h1>
<p>One common pattern of implicitly using a cache is called <strong>memoization</strong> (not <em>memo<strong>
      <u>r</u>
    </strong>ization</em>, though both <span style="color: rgb(37,37,37);">derive from </span>Latin<span style="color: rgb(37,37,37);"> </span>
  <em>memorandum</em>
  <span style="color: rgb(37,37,37);">, "to be remembered", better known as simply <em>memo</em>). Memoization caches the results of function calls, or method calls in object-oriented languages. It intercepts calls to methods, and returns a result that's stored in the cache instead of running the actual method, in case of a cache hit. When there's a cache miss, it calls the original data source, the method itself. Every call to a method in every combination of different arguments to the method is stored separately, so you'll only get a cached result if you call the same method with the same arguments more than once.</span>
</p>
<h2>
  <span style="color: rgb(37,37,37);">Pure functions</span>
</h2>
<p>
  <span style="color: rgb(37,37,37);">Some programming languages (e.g. <a href="https://common-lisp.net/">Common Lisp</a>) support memoization natively, especially functional programming languages which require functions to be pure, which means they always return the same value given the same arguments, having no dependencies on external state which might change (such as the file system, network, computer clock, or any other input that's not in the function arguments), nor does it make any such changes (called <strong>side effects</strong>). <strong>Pure functions</strong> are the best candidates for memoization since their values are guaranteed to never become stale, since they don't change. This removes the need for absolute TTL and for any revocation mechanism, which makes memoization of pure function much simpler. Memoization can be done for non-pure functions, but requires is more sensitive to staleness since you don't expect a function call to ever return data, especially if you aren't even aware that memoization is taking place. This is why a good revocation mechanism is critical when memoizing non-pure functions.</span>
</p>

>     <p>In version 4.0 of the .NET Framework, the <a href="https://msdn.microsoft.com/en-us/library/system.diagnostics.contracts.pureattribute.aspx">
>         <code>PureAttribute</code> </a>was added (as part of <a href="https://github.com/Microsoft/CodeContracts">Code Contracts</a>), which can decorate a method denoting that it is pure. The Caching Proxy currently does not detect this attribute, and so no special handling of it is performed (such as not requiring revoke keys to be specified).</p>

<h2>
  <span style="color: rgb(37,37,37);">Cache key in memoization</span>
</h2>
<p>
  <span style="color: rgb(37,37,37);">In any implicitly used cache in general, and in memoization specifically, the user never constructs and provides a cache key. Therefore a cache key must be automatically generated. For file system cache, for example, the cache key is the full path and name of the file. For memoization, it is the combination of an identifier of the method (if method overloading is supported, then an identifier for that specific overload) in addition to the arguments that were passed to the method. Unlike with explicitly used caches, in memoization the cache key has no relation to the actual data being cached. The revoke key, however, stays the same and must represent a way to revoke specific entities from the cache, therefore it usually identifies the entity (or with multi-level revokes, the parent or hierarchy as well).</span>
</p>
<h2>
  <span style="color: rgb(37,37,37);">Cache poisoning</span>
</h2>
<p>
  <span style="color: rgb(37,37,37);">When memoization is used in functional languages, it mostly stores <strong>immutable data </strong>(a data structure that once constructed cannot be modified), which is the only type of data structure that's usually allowed in most functional languages. In non-functional or multi-paradigm languages (such as C#), data structures are usually mutable unless specified otherwise. Immutable data is the best fit for memoization since there is no risk of modifying the data structure stored in it, therefore you are guaranteed to always get the exact data originally returned from the data source. But when it stores mutable data, specifically an object (where it has reference-type semantics), then you are able to modify the data that's stored in the cache. This modified data may then be returned in future calls to the same method and arguments, which is unexpected and can change the correctness of a program when memoization is introduced. This issue is called <strong>cache poisoning</strong>, and luckily there are a number of different ways to mitigate it.</span>
</p>

>     <p>The Service Proxy does not currently implement any of the solutions described below, therefore it is susceptible to cache poisoning. It is recommended you return only immutable types from memoized methods. If that's not possible, you should take extra precaution not to modify objects returned from a memoized method.</p>

<h3>
  <span style="color: rgb(37,37,37);">Enforcing immutability</span>
</h3>
<p>Using this technique you only allow immutable data to be returned by memoized methods, just like in functional programming languages. This can be done either at runtime (e.g. using reflection to determine if an object returned by a memoized method is immutable and throwing an exception if it is), or at compile type using a language feature that only allows immutable type (C# doesn't have such a feature yet) or via static analysis (e.g. Roslyn analyzer). The downside is that any mutable type that is returned by a method that you want to memoize must be made immutable before it can be used, which requires code changes that implicit caching tries to avoid.</p>
<h3>
  <span style="color: rgb(37,37,37);">Cloning</span>
</h3>
<p>
  <span style="color: rgb(37,37,37);">A new copy of the cached data is returned for every cache hit. The original copy is kept in the cache and is never given to any method caller. Since each caller that hits the cache gets a separate copy of the data, modification of it are allowed since they cannot affect other callers. This provides isolation without requiring code modification. The disadvantage is that deep-cloning an object has a performance cost depending on the object size and complexity, but it's usually minor.</span>
</p>
<h3>
  <span style="color: rgb(37,37,37);">Change detection</span>
</h3>
<p>
  <span style="color: rgb(37,37,37);">This is an optimization of the cloning technique for the case where most of the code never changes the returned object. You still keep the original object, but make only one extra copy of it (instead of one copy per cache hit). When the cache is hit, before returning the second copy, you verify that it hasn't been modified (either by comparing it to the original or by using an interceptor such as a transparent proxy). If it hasn't been modified, you can return it as-is. If it has been modified, you discard the second copy and create a new one. This minimizes the amount of cloning (thus reducing allocations and garbage collector pressure), but still requires some form of change detection. Some ways of detecting changes are more expensive than others (such as deep-comparing object), but some of the more sophisticated ways have limitations (transparent proxies only work on interfaces or virtual members). In any case, there is some cost with change detection, but it can potentially be lower than with cloning.</span>
</p>
<h2>
  <span style="color: rgb(37,37,37);">Transparent Proxy</span>
</h2>
<p>
  <span style="color: rgb(37,37,37);">For languages that natively support memoization, the compiler or runtime itself intercepts the call and redirects it to a memoizer. In the case of C#, no language support exists for such interception. Some compile-time tools exist that provide this missing feature (such as PostSharp) but they have significant disadvantages (mostly around tooling) that will not be detailed here. A more common way of intercepting methods is by using a <strong>transparent proxy</strong>, which is an object that sits between the caller and callee of a method. This is possible because .NET (and many other platforms) supports runtime code generation, which allows generating classes during the program's execution. If the caller is calling a method of an interface, he can be provided with a an instance of that interface which isn't the intended implementation, but rather the runtime-generated class that implements the same interface, the transparent proxy. It will in turn implement the interception logic, and will forward the call to the actual implementation if needed.</span>
</p>

>     <p>
>       <span style="color: rgb(37,37,37);">This is the method that both the Service Proxy and the Caching Proxy use to intercept calls (hence the </span>
>       <em>Proxy</em>
>       <span style="color: rgb(37,37,37);"> part in their names).</span>
>     </p>

<p>
  <span style="color: rgb(37,37,37);">
    <br/>
  </span>
</p>
