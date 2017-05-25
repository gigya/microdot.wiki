This document describe how to create a service with Microdot, step-by-step. We will create simple service called "InventoryService" it contains just two simple methods one for shiping item out of inventory and one for restocking it.  This guide is written for Visual Studio 2017 with projects targeted at .NET Framework 4.7.

## Using Paket
[Paket](https://fsprojects.github.io/Paket/) is an alternative to Microsoft's NuGet Package Manager which makes managing NuGets much easier. It allows specifying packages at the solution level instead of the project level, which keeps version synchronized (no more package consolidation).

1. Please follow the fours steps outlined in the **Downloading Paket and its Bootstrapper**
 section of the [Getting Started](https://fsprojects.github.io/Paket/getting-started.html) guide. You should end up with a `.paket` folder under your solution folder that contains `paket.exe`.
1. Create an empty `paket.dependencies` file in the root of your solution. The is the solution-wide equivalent of `packages.config` - you will specify any package you consume here. You can add this file to your solution so you can easily edit it from within Visual Studio.
1. Add the following text to the [`paket.dependencies`](https://fsprojects.github.io/Paket/dependencies-file.html) file:
```
source https://www.nuget.org/api/v2/

nuget Gigya.ServiceContract ~> 1.0
nuget Gigya.Microdot.Orleans.Hosting ~> 1.0
nuget Gigya.Microdot.Orleans.Ninject.Host ~> 1.0
```
This tells Paket we're using two NuGets in this solution, limiting their version to 1.x, equivalent to the NuGet version range of `[1.0,2.0)`. When using `paket update` command, Paket will update the packages to the highest non-prerelease versions that have a major version of 1. We don't other major versions because they can contain breaking changes (as per [Semantic Versioning](http://semver.org/)).

## Service Interface project

The service interface defines what operations your service provides to its callers. It is put in its own project so it can be published as a NuGet package, which can then be consumed by others, allowing them to call the service using the ServiceProxy.

1. Create a new class library project named `InventoryService.Interface`.
1. Add a new text file named [`paket.references`](https://fsprojects.github.io/Paket/references-files.html) with a single line: `Gigya.ServiceContract`. This instructs Paket to add the `Gigya.ServiceContract` NuGet package to this project.
1. Add a new text file named [`paket.template`](https://fsprojects.github.io/Paket/template-files.html) with a single line: `type project`. This instructs Paket that this project should be packaged as a NuGet.
1. Create a new C# interface file named `IInventoryService.cs` with the following content:
```csharp
using System;
using System.Threading.Tasks;
using Gigya.Common.Contracts.HttpService;

namespace InventoryService.Interface
{
    [HttpService(10000)]
    public interface IInventoryService
    {
        Task ShipItems(Product product, int quantity);
        Task RestockItems(Product product, int quantity);
    }

    public class Product
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
    }
}
```
Your service interface must adhere to a few requirements:
* It must be public
* All methods must return `Task` or `Task<T>`.
* You mustn't define any properties or indexers.
* It must be decorated with the `HttpService` attribute that contains its default base port.

## Grains project
1. Create a new class library project named `InventoryService.Grains`.
1. Add a new text file named `paket.references` with a single line: `Gigya.Microdot.Orleans.Hosting`.