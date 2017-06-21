# Configuration Repository
Microdot is using a flexible configuration repository, which enables configuring each entry (key) with different values per level. 

## Configuration Entry
A Configuration Entry is a point in the configuration repository where some specific data is stored. Microdot will use this entry as a key at the configuration repository, by which it can get the user's preferences for a specific issue.

The configuration is built as a tree, so that each configuration entry is a leaf on the tree, and has a parent node, wich in turn can have its own parent node, which finally will lead to the tree's root.

![configuration tree](https://user-images.githubusercontent.com/20515114/27336652-e9f94a56-55d8-11e7-967a-4e9840dcdc28.jpg)

## Configuration levels
A configuration level is a set of configuration values, which should take effect for services which are running under the specific level.  
A service level is defined by the currently running environment, and may be a combination of Service name, Data-Center, Environment, or any other attribute which was defined for this service.

It is possible to define different values for the same entry at different levels.
This may be needed, for instance, if there exists some service which requires some specific behavior, a Data-Center which requires configuring some specific connection details, and an Environment (like: dev, staging, prod) which may require a different logging-level.

Each configuration level inherits values from the level above it. This inheritance makes it possible to have some global configuration entries, which will contain default values for all levels, and some level-specific configurations for specific configuration entries on each level.

![configuration levels](https://user-images.githubusercontent.com/20515114/27321392-bf8a994a-55a2-11e7-9bf2-f1002d01bbbf.jpg)

## Configuration files
The configuration repository is stored in XML files.
Files are stored in folders, one folder for each configuration level.

### configPaths.json
The mapping of configuration levels to their matching folder is stored in a Json file.  
The file's location can be set by an Environment-Variable: **GIGYA_CONFIG_PATHS_FILE**. (By default, the file is stored at _D:\Gigya\Config\loadPaths.json_)  
The file is mapping a list of configuration level folders to their priority. The lower priority is considered to be the higher level.  
```
[
  {Pattern: 'D:/Microdot/Config/_Global/*.config',          	Priority:  1 },   
  {Pattern: 'D:/Microdot/Config/Services/$(appName)/*.config',  Priority:  2 },  
  {Pattern: 'D:/Microdot/Config/DataCenters/%DC%/*.config',  	Priority:  3 },  
  {Pattern: 'D:/Microdot/Config/Environments/%ENV%/*.config',  	Priority:  4 }
]
```
![config paths](https://user-images.githubusercontent.com/20515114/27336490-619327ea-55d8-11e7-8a53-b6298abb5985.jpg)  
In the example above, we use %DC% and %ENV%, which are pre-defined on the running service by Environment-variables.  
You can use any Environment-Variable to customize your own configuration levels.

### Config XML files
As mentioned before, each configuration entry is a leaf in the configuration tree.  
The configuration tree is described by an XML file. Each Element in the XML file is considered as a node in the tree, and each edge element or attribute is considered as a leaf in the tree.  
It is possible to configure the same tree in different ways.  
In the following example, the configuration files are are equivalent, and represents the same configuration entries:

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
```xml
<configuration>
	<Https.Certificates.DbCertificate CertificatePath="LocalMachine\MY\db_cert" />
    <Https.Certificates.CreditCardProviderCertificate CertificatePath="LocalMachine\MY\db_cert" />
</configuration>
```
```xml
<configuration>
	<Https.Certificates>
    	<DbCertificate CertificatePath="LocalMachine\MY\db_cert" />
    	<CreditCardProviderCertificate CertificatePath="LocalMachine\MY\db_cert" />
    </Https.Certificates>
</configuration>
```

## config objects
Configuration entries are mapped into Config Objects - objects that represent the configuration effective values in a .NET object.
A Config object is mapped from some root in the configuration tree, which is defined using a **[ConfigurationRoot]** attribute. All values of configuration entries under this root are mapped into fields and properties on this object.

You can get the configuration object simply by including it on your class' constructor. 
For instance, if you have a this config object:

```csharp
public class MyConfig: IConfigObject
{
...
}
```
Then you can specify it in your constructor:
```csharp
public class MyClass
{
   private Func<MyConfig> GetConfig { set; }
   public MyClass(Func<MyConfig> getConfig) 
   {
      GetConfig = getConfig;
   }
}
```
It is recommended to include the parameter decorated with Func<>, so that it will be updated automatically when configuration files are updated. As long as files were not changed, calling this Func will return the same instance, and its execution complexity will be O(1).

### dictionary
When a config object contains a property of type Dictionary, all config entries under this property-name will be mapped into this dictionary as key-value pairs.

For instance, if we have this object:
```csharp
[ConfigurationRoot("MyConfig", RootStrategy.ReplaceClassNameWithPath)]
public class MyConfigObject: IConfigObject
{
    public Dictionary<string, Country> Countries { get; set; }
}

public class Country
{
    public string Capital { get; set; }
    public ulong Population { get; set; }
}
```
then this configuration file:
```xml
<configuration>
    <MyConfig>
        <Countries> 
            <England Capital="London" Population="53100000" />
            <France  Capital="Paris"  Population="66810000" />
        </Countries>
    </MyConfig>
</onfiguration>
```
will be mapped to this object:

```csharp
new MyConfigObject
{
    Countries = new Dictionary<string, Country>()
    {
        ["England"] = new Country {Capital="London", Population=53100000},
        ["France"]  = new Country {Capital="Paris",  Population=66810000},
    }
}
```

## /config endpoint
When debugging a service, you may want to get its current configuration in order to check if things are not configured correctly.
For this purpose, every Microdot service exposes a "config" endpoint, which can be called from outside of the service and will return its current config tree with all values from all levels, specifying which value is the value that is currently being used.
In order to call the config endpoint, all you have to do is to call the service at the service's port, and add the prefix "/config". For instance, if your service is running on _localhost:4567_, you can call _http://localhost:4567/config_, and get a list of all configuration values, like this:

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