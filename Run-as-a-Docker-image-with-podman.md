
* [Choosing an Installation Option](/mspnp/AzureNamingTool/wiki/Installation)
* [Overview]($overview)
* [Steps](#steps)

## Overview
This process will allow you to deploy the Azure Naming Tool using Docker in your local environment.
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
7. Open a **Command Prompt**
8. Change the directory to the **AzureNamingTool** folder. For example:

```cmd
cd .\Downloads\AzureNamingTool
```

9. Run the following **Docker command** to build the image:

```cmd
podman build -t azurenamingtool .
```

> <br />**NOTE:**<br />
> Ensure the '.' is included in the command<br /><br />
10. Run the following **Docker command** to create a new container and mount a new volume:

```cmd
podman run -d -p 8081:8081 --mount type=volume,source=azurenamingtoolvol,target=/app/settings -e "ASPNETCORE_URLS=http://+:8081" azurenamingtool:latest
```

> <br />**NOTES:**<br />  
> * Substitute 8081 for any port not in use on your machine
> * You may see warnings in the command prompt regarding DataProtection and keys. These indicate that the keys are not persisted and are only local to the container instances.<br /><br />
11. Access the site using the following URL: *http://localhost:8081*

> <br />**NOTE:**<br />
> Substitute 8081 for the port you used in the docker run command<br /><br />