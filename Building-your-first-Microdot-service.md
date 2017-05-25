This document describe how to create a service with Microdot, step-by-step. We will create simple service called "InventoryService". This guide is written for Visual Studio 2017 with projects targeted at .NET Framework 4.7.

## Using Paket
[Paket](https://fsprojects.github.io/Paket/) is an alternative to Microsoft's NuGet Package Manager which makes managing NuGets much easier. It allows specifying packages at the solution level instead of the project level, which keeps version synchronized (no more package consolidation).

1. Please follow the fours steps outlined in the **Downloading Paket and its Bootstrapper**
 section of the [Getting Started](https://fsprojects.github.io/Paket/getting-started.html) guide. You should end up with a `.paket` folder under your solution folder that contains `paket.exe`.
1. Create an empty `paket.dependencies` file in the root of your solution. The is the solution-wide equivalent of `packages.config` - you will specify any package you consume here. You can add this file to your solution so you can easily edit it from within Visual Studio.
1. Add the following text to the [`paket.dependencies`](https://fsprojects.github.io/Paket/dependencies-file.html) file:
```
source https://www.nuget.org/api/v2/

nuget Gigya.ServiceContract ~> 2.0
nuget Gigya.Microdot.Interfaces ~> 1.0
nuget Gigya.Microdot.Orleans.Hosting ~> 1.0
nuget Gigya.Microdot.Orleans.Ninject.Host ~> 1.0
nuget Microsoft.Orleans.OrleansCodeGenerator
nuget Microsoft.Orleans.OrleansCodeGenerator.Build
```
This tells Paket we're using four Microdot NuGets in this solution, limiting their version to specific major versions (e.g. `~> 1.0` is equivalent to the NuGet version range of `[1.0,2.0)`) and two Orleans NuGets with their versions not specified (will be constrained by the Microdot NuGet dependency requirements). When using `paket update` command, Paket will update the packages to the highest non-prerelease versions that have a major version of 1. We don't other major versions because they can contain breaking changes (as per [Semantic Versioning](http://semver.org/)).

## Service Interface project

The service interface defines what operations your service provides to its callers. It is put in its own project so it can be published as a NuGet package, which can then be consumed by others, allowing them to call the service using the ServiceProxy. In this example, it contains two simple methods - one used for shipping items out of inventory and one for restocking it.

1. Create a new class library project named `InventoryService.Interface`.
1. Add a new text file named [`paket.references`](https://fsprojects.github.io/Paket/references-files.html) with a single line: `Gigya.ServiceContract`. This instructs Paket to add the `Gigya.ServiceContract` NuGet package to this project.
1. Add a new text file named [`paket.template`](https://fsprojects.github.io/Paket/template-files.html) with a single line: `type project`. This instructs Paket that this project should be packaged as a NuGet.
1. Run `paket.exe install` (in the `.paket` folder) to download and install the `Gigya.ServiceContract` in the project.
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
* You must not define any properties or indexers.
* It must be decorated with the `HttpService` attribute that contains its default base port.

## Grains project
This project will contains grains and their interfaces. This includes the Service Grain and other grains. Orleans generates serialization and client code during build time and runtime, so two additional NuGets are required to support it.
1. Create a new class library project named `InventoryService.Grains`.
1. Add a reference to the Service Interface project.
1. Add a new text file named `paket.references` with a the following:
```
Microsoft.Orleans.OrleansCodeGenerator
Microsoft.Orleans.OrleansCodeGenerator.Build
Gigya.Microdot.Interfaces
```
4. Run `paket.exe install` (in the `.paket` folder).
1. Add a C# class file with named `ProductGrain.cs` with the following content:
```csharp
using Orleans;
using System;
using System.Threading.Tasks;

namespace InventoryService.Grains
{
    public interface IProductGrain : IGrainWithGuidKey
    {
        Task<int> GetCurrentStock();
        Task ModifyStock(int quantity);
    }

    public class ProductGrain : Grain, IProductGrain
    {
        private int CurrentStock { get; set; }

        public Task<int> GetCurrentStock()
        {
            return Task.FromResult(CurrentStock);
        }

        public Task ModifyStock(int quantity)
        {
            var updatedStock = CurrentStock + quantity;

            if (updatedStock < 0)
                throw new InvalidOperationException($"Not enough stock to complete the operation. Only {CurrentStock} items in stock.");

            if (updatedStock > 1000)
                throw new InvalidOperationException($"Cannot add stock - operation will cause the stock to exceed maximum of 1000 by {updatedStock - 1000}.");

            CurrentStock = updatedStock;

            if (updatedStock < 5)
            {
                // TODO: Send low stock warning -or- order more stock.
            }

            return Task.CompletedTask;
        }
    }
}
```
6. Add a C# class file with named `InventoryServiceGrain.cs` with the following content:
```csharp
using InventoryService.Interface;
using Orleans;
using Orleans.Concurrency;
using System.Threading.Tasks;

namespace InventoryService.Grains
{
    public interface IInventoryServiceGrain : IInventoryService, IGrainWithIntegerKey { }

    [Reentrant]
    [StatelessWorker]
    public class InventoryServiceGrain : Grain, IInventoryServiceGrain
    {
        public async Task RestockItems(Product product, int quantity)
        {
            var grain = GrainFactory.GetGrain<IProductGrain>(product.Id);
            await grain.ModifyStock(quantity);
        }

        public async Task ShipItems(Product product, int quantity)
        {
            var grain = GrainFactory.GetGrain<IProductGrain>(product.Id);
            await grain.ModifyStock(-quantity);
            
            // TODO: Send notification to customer that item has shipped
        }
    }
}
```

## Main project

The main project will be the executable and contain your Microdot host and Dependency Injection configuration (Ninject Bindings).
1. Create a new console application project named `InventoryService`.
1. Add a reference to the Service Interface and Grains project.
1. Add a new text file named `paket.references` with a the following line `Gigya.Microdot.Orleans.Ninject.Host`
4. Run `paket.exe install` (in the `.paket` folder).
1. Add a C# class file with named `InventoryServiceHost.cs` with the following content:
