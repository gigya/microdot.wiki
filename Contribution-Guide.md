This project accepts and encourages contributions to any aspect of the project - features, bug fixes, documentation, code review, community support, etc. Items marked with the 'up-for-grabs' label are good candidates for contributing.

## Compiling and running tests
1. Download the sources
1. Run ./paket/restore.bat to download all NuGet packages using Paket. Alternatively, you can install [Paket for Visual Studio](https://marketplace.visualstudio.com/items?itemName=SteffenForkmann.PaketforVisualStudio) which will do this automatically.
1. Build the solution
1. The tests use NUnit. To run them from within Visual Studio, install [NUnit 3 Test Adapter](https://marketplace.visualstudio.com/items?itemName=NUnitDevelopers.NUnit3TestAdapter). If you have [ReSharper](https://www.jetbrains.com/resharper/) installed, you can use it to run the tests instead.
1. If you are using NUnit 3 Test Adapter to run the tests, open the **Test** menu, select **Test Settings**, select **Default Processor Architecture** and click on **X64**. This is required because currently Microdot only supports running in 64-bit mode.
1. If you are using ReSharper to run the tests, open the **ReSharper** menu and click on **Options...**. In the options windows, on the left side category selection, click on **Unit Testing** (under **Tools**) then uncheck the **Shadow-copy assemblies being tested** checkbox.
1. Open an administrator command prompt (WinKey+X, A, Alt+Y) and enter the following command, replacing `YourUsernameHere` with your windows account name (including domain name if applicable):  
`netsh http add urlacl url=http://+:6555/ user=YourUsernameHere`  
This allows Microdot to listen to HTTP requests on port 6555 without administrator privileges. Alternatively, you can run Visual Studio as Administrator.
1. Run all the tests in the solution.

## Signing the Contributor License Agreement
Before we can accept contributions from you, you must sign our Contributor License Agreement. To do that:  
1. 

## Coding Conventions

## Automated Tests

## Submitting a Pull Request

## Code Review