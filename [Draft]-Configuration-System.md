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

## Configuration Objects
To access the configuration from code, you use configuration objects - strongly typed objects that are populated with values from corresponding entries. A Config object is mapped from some root in the configuration tree. All values of configuration entries under this root are mapped into fields and properties on this object. By default, it is mapped from a top-level node with same name as object's class name, but it is possible to map it from another tree root by adding a `[ConfigurationRoot]` attribute to the config object (see below).

An configuration object must implement the marker interface `IConfigObject` and can optionally be decorated by a `[ConfigurationRoot]` attribute. Each public property is mapped to a configuration entry and must have a public getter and setter. You can optionally specifiy a default value which will be used if no value was specified in the configuration. The object mapping and population is done with [Json.NET](http://www.newtonsoft.com/json), so the type of the property can be any type that it can handle, including complex types. Also, you can use `[JsonProperty]` (or any other Json.NET attribute) to control the mapping of the object.

Below is an example of a configuration object that has a mix of primitive and complex properties.

```csharp
public class ProfileImageConfig : IConfigObject
{
   public bool PreserveAspectRatio { get; set; } = true;
   public string MissingImageText { get; set; } = "No Image";
   public ImageSize MaximumImageSize { get; set; } = new ImageSize { Height = 200, Width = 200 };
   public ImageSize MinimumImageSize { get; set; } = new ImageSize { Height = 32, Width = 32 };
}

public class ImageSize
{
   public int Height { get; set; }
   public int Width { get; set; }
}
```

Given the above classes, the following XML configuration will populate some of it's fields:

```xml
<configuration>
    <ProfileImageConfig PreserveAspectRatio="false">
        <MinimumImageSize Height="48" />
        <MaximumImageSize Height="120" Width="100" />
    </ProfileImageConfig>
</configuration>
```

And will result in the following final values in the object:

![ProfileImageConfig values](https://user-images.githubusercontent.com/1709453/27428268-361f9b0c-574a-11e7-9170-68bddf151257.png)  
<sub>_Rendered using [LINQPad](https://www.linqpad.net/)'s world-famous `.Dump()` extension method._</sub>

### Getting a Configuration Object in Code

Even though you can simply add your configuration object as constructor argument and dependency injection will provide you with an populated instance, you won't get any changes that are made to the configuration after you've recieved the object instance. Therefore, it is recommended that you request a `Func<T>` factory of the configuration object, and use it for each flow that requires the configuration.

For example, if you have a class that renders profile images, it could look like the following:

```csharp
public class ProfileImageRenderer
{
   Func<ProfileImageConfig> GetConfig { get; set; }

   public ProfileImageRenderer(Func<ProfileImageConfig> getConfig)
   {
       GetConfig = getConfig;
   }
   
   public async Task<byte[]> Render(long userId)
   {
       var config = GetConfig();
       
       var originalImage = await GetUploadedProfileImage(userId);
       
       if (originalImage.Size.Width > config.MaximumImageSize.Width)
       {
           /// TODO: Reduce image size
       }
   }
}
```

Using a `Func<T>` to return the configuration object has always provides the most recent configuration, but is optimized for the case when nothing changes and will return the same object in that case. While the configuration may change during execution of the `Render` method, the retrieved object won't be changed thus providing internal consistency withing the object (known as _object tearing_). The next time the `Func<T>` is called, it will return a new instance of the object with the updated configuration. Note that because we reuse the same object for multiple calls to `Func<T>` in which the configuration hasn't changed, you should never mutate the returned object because that will affect all other parts of the code which use the configuration.

### Dictionary Properties
Sometimes you need to store a collection of complex objects in your configuration, which is where dictionary properties on configuration objects can be of great help.
When you define a property that has with a type of `IDictionary<TKey, TValue>` where `TKey` is `string`, all configuration entries under this entry with the property's name will be mapped into this dictionary as key-value pairs.

Example:

```csharp
public class DatabaseConfig : IConfigObject
{
   public int MaxAllowedConnections { get; set; } = 100;
   public TimeSpan ConnectionTimeout { get; set; } = TimeSpan.FromMinutes(2);
   public Dictionary<string, DatabaseConnection> Connections { get; set; }    
}

public class DatabaseConnection
{
    public string HostName { get; set; }
    public int Port { get; set; } = 7777;
    public string Username { get; set; }
    public string Password { get; set; }
    public string DatabaseName { get; set; }
}
```

In the following configuration, _ConnectionTimeout_ is changed from the default 2 minutes to 30 seconds, and two connections are defined:

```xml
<configuration>
    <DatabaseConfig ConnectionTimeout="00:00:30">
        <Connections>
        	<Storefront HostName="db1" Username="MyAppUser" Password="MyAppPassword" />
        	<Audit HostName="auditdb" Username="MyAppUser" Password="MyAppPassword" DatabaseName="Audit" />
        </Connections>
    </DatabaseConfig>
</configuration>
```

### ConfigurationRootAttribute

Configuration objects can be created from any arbitrary point in XML file, right now three strategies are supported, the default one is to map configuration Class to node under XML root with same name this the strategy that was used in the example in the previous section.

In addition we have two more that are controlled via ```ConfigurationRootAttribute``` that can be placed on the class definition of configuration object.

It accepts value of the following enum:

```csharp
  public enum RootStrategy
  {
    AppendClassNameToPath,
    ReplaceClassNameWithPath,
  }
```

```ReplaceClassNameWithPath``` - is used if you want to point to any arbitrary point in XML tree.
```AppendClassNameToPath``` - is used when you want to use class name with arbitrary prefix in the tree.

So if XML in example above would be wrapped with additional element like this:
 
```xml
<configuration>
**  <Databases>**
    <DatabaseConfig ConnectionTimeout="00:00:30">
        <Connections>
        	<Storefront HostName="db1" Username="MyAppUser" Password="MyAppPassword" />
        	<Audit HostName="auditdb" Username="MyAppUser" Password="MyAppPassword" DatabaseName="Audit" />
        </Connections>
**    </DatabaseConfig>**
  </Databases>
</configuration>
```

You can use attribute to map DatabaseConfig to the correct point in XML tree in two ways:

```csharp
[ConfigurationRoot("Databases.DatabaseConfig", RootStrategy.ReplaceClassNameWithPath)]
public class DatabaseConfig : IConfigObject

[ConfigurationRoot("Databases", RootStrategy.AppendClassNameToPath)]
public class DatabaseConfig : IConfigObject
```

### Validation Attributes

TODO: Explain how and when the validation happens, link to article the explains the validation system, talk about it being recursive, talk about what happens when validation fails (on startup, during config update).

## Encryption

Microdot supports encrypted values on configuration files. 
The encrypted text should be decorated with ```$enc()```, for example: 
```xml
<ConnectionString>$enc(==Tohoioso_oIoso_oAono_oEonocoroyopotoeodo_oToeoxoto==)</ConnectionString>
```
Microdot does not contain default encryption implementation.
In order to implement your encryption method, you need to set value of two static fields. For example:
```csharp
public void SetEncryptor()
{
  ConfigItem.ConfigDecryptor = x => x.Replace("o","").Replace("_"," ");
  ConfigItem.IsValidEncryptedStringFormat = x => x.StartsWith("==") && x.EndsWith("==");
}
```

## Configuration Endpoint
When debugging a service, you may want to view its current configuration in order to check if things are configured correctly. For this purpose, every Microdot service exposes a configuration endpoint, which can be called from outside service and return its current configuration tree with all values from all levels, specifying which value is the value that is currently being used. In order to call the config endpoint, call the service at the service's port at url of `/config`.  

For example, if your service is running on `localhost:4567`, you can call `http://localhost:4567/config`, and get a list of all configuration values (under the _Configuration Entries_ section) and some more runtime data in plain text. It will look something like this:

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

If you want this information in JSON format, you can call the url `/config?format=json` instead.