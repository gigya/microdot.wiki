## Customization by Environment Variables
Microdot is making use of environment variables as a customization tool.
When application is loaded, it reads a json file which set values for environment variables. It will set only variables which were not already set.  

The EnrironmentVariables file includes all information about the application currently running, like: Data-Center, Environment, and path for LoadPaths file. 
If Environment variable is alerady defined, the value will not be overriden.

The json file defines a value for each environment variable, and may look like this:
```json
{
    "DC": "eu",
    "ENV": "dev",
    "GIGYA_CONFIG_PATHS_FILE": "D:\\Microdot\\Config\\configPaths.json",
    "GIGYA_CONFIG_ROOT": "D:\\Microdot\\config\\"
}
```

Path to EnvironmentVaribles json is defined by environment variable *GIGYA_ENVVARS_FILE*.  
By default, it will search for this file at _D:\Gigya\EnvironmentVariables.json_.  
If file not exists, all environemtn variables will remain as it was set by OS when running the application.
