
* [Choosing an Installation Option](/mspnp/AzureNamingTool/wiki/Installation)
* [Overview]($overview)
* [Steps](#steps)

## Overview
The Azure Naming Tool can be installed as a stand-alone .NET Core application. The installation process will vary, depending on your hosting environment.

## Steps
1. Scroll up to the top, left corner of this page.
2. Click on the **AzureNamingTool** link to open the root of this repository.
3. In the right menu, select the desired **Release**.
> <br />**NOTE:**<br />
> It is recommended to use the **Latest Stable Release**.<br /><br />
4. Under Assets, select **AzureNamingTool.zip**.
5. Open your **Downloads** folder using File Explorer.
6. Extract the contents of the ZIP archive.

> <br />**NOTE:**<br />
> Validate the project files extracted successfully and match the contents in the GitHub repository.<br /><br />
7. Open a **Command Prompt** in the extracted folder
8. Run the following **dotnet** command to build the project:

```cmd
dotnet build
```
  
9. Build/Publish the .NET Core application to a deployment directory. [Publish an ASP.NET Core app to IIS](https://learn.microsoft.com/en-us/aspnet/core/tutorials/publish-to-iis?view=aspnetcore-6.0&tabs=visual-studio)
10. In your IIS/Apache environment, create a new .NET application with the source as the deployment directory.