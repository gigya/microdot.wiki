# Configuration Repository
Microdot uses a flexible configuration repository based on XML files, which are arranged in a hierarchy. This enables configuring each entry (key) with different values per level. 

## Configuration Entry
A configuration entry is a point in the configuration repository where some specific data is stored. Each entry has a key and a value. The key is the location of the entry in the XML (similar to its XPath), while the value is the actual data stored. For example, the following XML represent an entry with the key `Logging.IncludeStackTrace` and value `true`.

```xml
<configuration>
    <Logging IncludeStackTrace="true" />
</configuration>
```

As is the nature of XML, all entries sit in a tree-like structure. The keys are a flattened representation of the path leading to the entry. Each configuration entry is a leaf on the tree, and has a parent entry, which in turn can have its own parent entry, which finally will lead to the tree's root, `<configuration>` (which is always excluded from the entry's key). XML elements and attributes are treated equally (except attributes cannot have child entries), so a an entry's value can either be an attribute's value (`Key="value"`) or an element's content (`<Key>value</Key>`) or any mix of the two.

![configuration tree](https://user-images.githubusercontent.com/20515114/27336652-e9f94a56-55d8-11e7-967a-4e9840dcdc28.jpg)  
> Example of a configuration tree

## Configuration levels
A configuration level is a set of configuration values, which should take effect for services which are running under the specific level.  
A service level is either static (such as a global/default level) or defined by the currently running environment. It can represent configuration that is specific to a certain service, data center, environment, etc.

It is possible to define different values for the same key at different levels. This is needed when the same service is installed in different environments that require different values. For instance, a service requires a feature to be toggled on by default, but in a specific environment it must be toggled off. Or if different data centers have different database connection strings, or if different environments (dev, staging, prod) require a different logging-level.

Each configuration level inherits values from the level above it, and possibly overrides them. This inheritance makes it possible to have some global configuration entries, which will contain default values for all levels, and some level-specific configurations for specific configuration entries on each level. A service will only see the the configuration after all the levels applied, which is the effective configuration.

![configuration levels](https://user-images.githubusercontent.com/20515114/27419710-06ffa9ee-572b-11e7-8f03-ee1c95f47e77.jpg)

## Configuration files
The configuration repository is stored in XML files.
Files are stored in folders, one folder for each configuration level.

### configPaths.json
The mapping of configuration levels to their matching folder is stored in a JSON file that usually named `configPaths.json`. The file's location can be set by an environment variable named **GIGYA_CONFIG_PATHS_FILE**. (By default, the file is stored at _D:\Gigya\Config\loadPaths.json_).  
The file is a list of configuration folders, each representing a level, sorted by their priority. The lowest priority is considered to be the first level. Any level with a higher priority will override it.

```json
[
  { "Pattern": "D:/Microdot/Config/_Global/*.config", "Priority" : 1 },   
  { "Pattern": "D:/Microdot/Config/_Global/Services/$(appName)/*.config", "Priority": 2 },  
  { "Pattern": "D:/Microdot/Config/DataCenters/%DC%/*.config",	"Priority": 3 },  
  { "Pattern": "D:/Microdot/Config/DataCenters/%DC%/Environments/%ENV%/*.config", "Priority": 4 }
]
```
![config paths](https://user-images.githubusercontent.com/20515114/27382889-5f43ecae-5691-11e7-9305-16e19704899e.jpg)

In the example above, we use `$(appName)` which is a special token that is replaced by the name of your service, and we use `%DC%` and `%ENV%` which are environment variables. You can use any environment variable to customize your own configuration levels by enclosing the environment variable name between two percent signs (`%`). `$(appName)` and environment variables can also be used inside configuration values (but not keys).

### XML Elements vs. Attributes
As mentioned before, it is possible to specify configuration in different ways. Let's take two entries as an example:

* Key: `Https.Certificates.DbCertificate.CertificatePath`, Value: `LocalMachine\MY\db_cert`
* Key: `Https.Certificates.CreditCardProviderCertificate.CertificatePath`, Value: `LocalMachine\MY\cc_cert`

In the following example, the configuration files are are equivalent, and represents the same two configuration entries.

Fully expanded XML elements with content (most verbose)
```xml
<configuration>
  <Https>
    <Certificates>
      <DbCertificate> 
        <CertificatePath>LocalMachine\MY\db_cert</CertificatePath>
      </DbCertificate>
      <CreditCardProviderCertificate> 
        <CertificatePath>LocalMachine\MY\cc_cert</CertificatePath>
      </CreditCardProviderCertificate>
    </Certificates>
  </Https>
</configuration>
```

Fully expanded XML elements with attributes
```xml
<configuration>
  <Https>
    <Certificates>
      <DbCertificate CertificatePath="LocalMachine\MY\db_cert" />
      <CreditCardProviderCertificate CertificatePath="LocalMachine\MY\cc_cert" />
    </Certificates>
  </Https>
</configuration>
```

Collapsed XML elements with attributes (most compact)
```xml
<configuration>
  <Https.Certificates.DbCertificate CertificatePath="LocalMachine\MY\db_cert" />
  <Https.Certificates.CreditCardProviderCertificate CertificatePath="LocalMachine\MY\db_cert" />
</configuration>
```

Inconsistent mix just to illustrate a point
```xml
<configuration>
  <Https.Certificates>
    <DbCertificate CertificatePath="LocalMachine\MY\db_cert" />
    <CreditCardProviderCertificate.CertificatePath>LocalMachine\MY\db_cert</CreditCardProviderCertificate.CertificatePath>
  </Https.Certificates>
</configuration>
```

## Automatic Change Detection
All files that read by the configuration system are monitored for changes. When a change is detected, new values are loaded and the effective value is re-calculated by applying the overrides in the various levels. Any request made to the configuration system will then receive these updated values.

After a file change is detected, the configuration will wait for 5 seconds before it actually reloads the files, to prevent multiple file changes from causing repeated re-calculations.

During a reload, if any file has invalid XML (or cannot be successfully parsed for any reason), then the whole reload process is aborted and the existing configuration entries (before the reload) are used, and a warning is written to the log. Another attempt is made each time more changes are detected.

## Config Objects
In your code you access configuration entries using config objects - strongly typed objects that are populated with values from corresponding entries. A Config object is mapped from some root in the configuration tree. All values of configuration entries under this root are mapped into fields and properties on this object. By default, it is mapped from a top-level node with same name as class name, but it is possible to map it from another tree root, by adding a **[ConfigurationRoot]** attribute to the config object. 

```csharp
public class OrleansConfig : IConfigObject
{
   public int MaxActiveThreads { get; set; }
   public string MetricsTableWriteInterval { get; set; } = "00:00:01"; // Default value
   public ZooKeeperConfig ZooKeeper { get; set; }
}

public class ZooKeeperConfig 
{
   public string ConnectionString { get; set; }
}
```
> Config object example

If you want to get the populated configuration object, you can simply include a parameter on your class' constructor for a factory of the configuration object, in the form of a `Func<T>`:

```csharp
public class ThreadsProvider
{
   int currentThreadsCount;
   private Func<OrleansConfig> GetConfig { set; }
   public ThreadsProvider(Func<OrleansConfig> getConfig) 
   {
      GetConfig = getConfig;
   }
   
   public Thread CreateNewThread()
   {
      var config = GetConfig();
      if (currentThreadsCount >= config.MaxActiveThreads)
         throw new Exception ("Exceeded maximum number of active threads");
      
      /// (return a new thread)
   }
}
```
> Example of using a config object  

As shown in the example above, it is recommended that the parameter will be decorated with Func<>. This will make sure that the object contains a fresh configuration.  
As long as configuration files are not changed, the Func will return the same instance of config object on each call, and its execution complexity will be O(1).
If configuration is updated while service is running, a new instance of the object will be returned.

### Dictionary
When a config object contains a property of type Dictionary, all config entries under this property-name will be mapped into this dictionary as key-value pairs.

For instance, the following object
```csharp
[ConfigurationRoot("Https",RootStrategy.ReplaceClassNameWithPath)] // define root node on configuration tree
public class HttpsConfiguration : IConfigObject
{
	public Dictionary<string, CertificateConfig> Certificates { get; set; }    
}

public class CertificateConfig
{
	[Required]
	public string CertificatePath { get; set; }
}
```
with the configuration files above, will be mapped to this object:
```csharp
new HttpsConfiguration
{
    Certificates = new Dictionary<string, CertificateConfig>()
    {
        ["DbCertificate"] = new CertificateConfig {CertificatePath="db_cert"},
        ["CreditCardProviderCertificate"]  = new CertificateConfig {CertificatePath="cc_cert"},
    }
}
```

## /config endpoint
When debugging a service, you may want to have its current configuration in order to check if things are not configured correctly.  
For this purpose, every Microdot service exposes a "config" endpoint, which can be called from outside service and return its current configuration tree with all values from all levels, specifying which value is the value that is currently being used.  
In order to call the config endpoint, all you have to do is to call the service at the service's port, and add the prefix "/config". For instance, if your service is running on _localhost:4567_, you can call _http://localhost:4567/config_, and get a list of all configuration values and some more runtime data.  
It will look something like this:

```
===   Hash of everything: 1835166307     ===




===   Environment Variables (hash 359924621)     ===

DC                          = eu
ENV                         = staging
GIGYA_CONFIG_PATHS_FILE     = d:/gigya/config/configPaths.json
GIGYA_CONFIG_ROOT           = d:/gigya/config/
...

===     Assembly Versions (hash -1098675723)     ===

(service)                                             2.1.3.9072 
MyService                                             2.1.3.9072 
MyService.Interface                                   2.1.3.9072 
Gigya.Microdot.Configuration                          1.0.0.84
Gigya.Microdot.Fakes                                  1.0.0.84
Gigya.Microdot.Hosting                                1.0.0.84
Gigya.Microdot.Interfaces                             1.0.0.84
Gigya.Microdot.Ninject                                1.0.0.84
Gigya.Microdot.Ninject.Host                           1.0.0.84
...

===       Runtime Info (hash -1545482989)        ===

ApplicationName               = MyService
HostName                      = EU-MACHINE-NI1A-S22
InstanceName                  = 20170618104357Z
OSUser                        = NT AUTHORITY\SYSTEM
OSVersion                     = Microsoft Windows NT 6.1.7601 Service Pack 1
...

===   Configuration Entries (hash -1568813744)   ===

Log.MaxQueuedLoggingEvents = "1000" [d:\gigya\config\eu\general.config] [UNUSED]
                       ~~~> "5000" [d:\gigya\config\_global\general.config] [USED]
logging.ClassLogLevel.Enabled = "false" [d:\gigya\config\_global\general.config] [USED]
Logging.ExcludeParams = "false" [d:\gigya\config\_global\general.config] [USED]
...
```