This document describe how to create a service with Microdot, step-by-step. We will create simple service called "InventoryService". This guide is written for Visual Studio 2017 with projects targeted at .NET Framework 4.7.

## Using Paket
[Paket](https://fsprojects.github.io/Paket/) is an alternative to Microsoft's NuGet Package Manager which makes managing NuGets much easier. It allows specifying packages at the solution level instead of the project level, which keeps version synchronized (no more package consolidation).

1. Please follow the fours steps outlined in the **Downloading Paket and its Bootstrapper**
 section of the [Getting Started](https://fsprojects.github.io/Paket/getting-started.html) guide. You should end up with a `.paket` folder under your solution folder that contains `paket.exe`.
2. Create an empty `paket.dependencies` file in the root of your solution. The is the solution-wide equivalent of `packages.config` - you will specify any package you consume here. You can add this file to your solution so you can easily edit it from within Visual Studio.
3. Add the following text to the `paket.dependencies` file:  
```
source https://www.nuget.org/api/v2/

nuget Gigya.Microdot.ServiceContract ~> 1.0
nuget Gigya.Microdot.Orleans.Ninject.Host ~> 1.0
```
This adds two NuGets to the solution, limiting their version to 1.x so that new major version aren't automatically used.

## Service Interface

The service interface defines what operations your service provides to its callers. It is put in its own project so it can be published as a NuGet package, which can then be consumed by others so they can call the service using the ServiceProxy.

1. Create a new class library project.