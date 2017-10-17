MicroDot functional testing provides a way to checking running service with mock dependency. 


## Testing Host Binding
```
public class MyServiceHost : MicrodotOrleansServiceHost
    {
       
        protected override string ServiceName => "MyService";
        protected override void Configure(IKernel kernel, OrleansCommonConfig commonConfig)
        {
            ...
        }
}
  
public class TestMyServiceHost : MyService
    {
        protected override void Configure(IKernel kernel, OrleansCommonConfig commonConfig)
        {
            base.Configure();
            // Rebind for test
         }
}
```
## Initialize Infra on NUnit AppDomain
 ``` 
_initializer = new TestingKernel<ConsoleLog>((kernel) =>
                {
                       ....
                });
```
You should dispose of it at the end of your tests.

## Start Service Tester
The host will start on another AppDomain, every test assembly should run on a different port (tests in different assemblies may run in parallel).

 ```
_serviceTester =_initializer.Kernel.GetServiceTester<MyServiceHost>(basePortOverride:ServiceTesterPort);
```
You should dispose ServiceTester at the end of your tests.

 
## Create Test
```
[Test]
public async Task SimpleTest()
{
    var myService = _serviceTester.GetServiceProxy<IMyService>();
    (await myService.areYouOk()).ShouldBeTrue();
}
```