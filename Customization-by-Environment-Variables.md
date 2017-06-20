## Customization by Environment Variables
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
