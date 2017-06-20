# Configuration Repository
Microdot is using a flexible configuration repository, which enables configuring each entry (key) with different values per level, like: per Service, per Data-Center and per Environment.

## Configuration Entry
A Configuration Entry is a point in the configuration repository where some specific data is stored. Microdot will use this entry as a key at the configuration repository, by which it can get the user's preferences for a specific issue.

The configuration is built as a tree, so that each configuration entry is a leaf on the tree, and has a parent node, wich in turn can have its own parent node, which finally will lead to the tree's root.

![configuration tree](https://user-images.githubusercontent.com/20515114/27319601-f39c2d82-559a-11e7-8c4f-dd7d60f2db80.jpg)

## Configuration levels
A configuration level represents the specific level on which configuration should take affect.
A level may be a micro-service which requires some specific behavior, a Data-Center which requires to configure some specific connection details, or an Environment within the Data-Center (like: dev, staging, prod) which may use a different logging-level.
Each configuration entry may have a different value at each configuration level.
This way you can define, for instance, a different configuration for a service running on "dev" environment than for a service which is running on "prod" environment.

Each configuration level inherits values from the level above it. This inheritance makes it possible to have some global configuration entries, which will contain a default values for all levels, and some level-specific configuration for specific configuration entries on each level.

![configuration levels](https://user-images.githubusercontent.com/20515114/27321392-bf8a994a-55a2-11e7-9bf2-f1002d01bbbf.jpg)

## Configuration files
The configuration repository is stored in XML files.
Files are stored in dedicated directories. Configuration for each level is stored in its own directory.

### loadPaths.json file
The list of directories for each configuration levels is stored in a Json file called LoadPaths.
By default, the file is stored at _D:\Gigya\Config\LoadPaths.json_.
It contains a list of directories with priorities. The higher priority is considered to be higher level in the tree. Lower-priory levels will inherit the values of their parent level, and where needed, will override it with their own config values.

(loadPaths file example)

### Config XML files
As mentioned before, each config entry is a leaf in the configuration tree.
The configuration tree is described by an XML file. Each Element in the XML file is considered as a node in the tree, and each edge element or attribute is considered as a leaf in the tree.
It is possible to configure the same tree in different ways. 
Here is some example of equivalent configuration entries:

(element entry, attribute entry, dot-separated entry, lower-case/upper-case entry)

## Customization - Environment Variables
Microdot is making use of environment variables as a customization tool.
When application is loaded, it reads a json file which defines all environment variables which were not defined before. This file is located by default at _D:\Gigya\EnvironmentVariables.json_, but if the environment variable *GIGYA_ENVVARS_FILE* is set, it will use this path instead.

The EnrironmentVariables file includes all information about the application currently running, like: Data-Center, Environment, and path for LoadPaths file. 
If Environment variables are alerady defined, the enrvironmentVariables file would not override them.
The file may look like this:
```json
{
    "DC": "eu",
    "ENV": "dev",
    "GIGYA_CONFIG_PATHS_FILE": "D:\\gigya\\Config\\loadPaths.json",
    "GIGYA_CONFIG_ROOT": "D:\\gigya\\config\\"
}
```

The loadPaths file is making use of these environment variables, to generate the list of directories per each configuration level.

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
GIGYA_CONFIG_PATHS_FILE     = d:/gigya/config/loadPaths.json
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

Accounts.counters.defaultCountersPerSite = "50" [d:\gigya\config\_global\general.config] [UNUSED]
Accounts.counters.defaultMaxPathDepth = "2" [d:\gigya\config\_global\general.config] [UNUSED]
Log.MaxQueuedLoggingEvents = "1000" [d:\gigya\config\eu\general.config] [UNUSED]
                       ~~~> "5000" [d:\gigya\config\_global\general.config] [USED]
logging.ClassLogLevel.Enabled = "false" [d:\gigya\config\_global\general.config] [USED]
Logging.ExcludeParams = "false" [d:\gigya\config\_global\general.config] [USED]
```