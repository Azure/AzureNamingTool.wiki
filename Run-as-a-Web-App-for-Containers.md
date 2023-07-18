
* [Choosing an Installation Option](/mspnp/AzureNamingTool/wiki/Installation)
* [Overview]($overview)
* [Steps](#steps)
<br />
## Overview
The Azure Naming Tool requires persistent storage for the configuration files when run as a container. The following processes will explain how to create this volume for your Azure App Service Container. All configuration JSON files will be stored in the volume to ensure the configuration is persisted.
<br />
<br />

> <br />**NOTE:**<br />
> For many of the steps, a sample process is provided. However, there are many ways to accomplish each step.<br /><br />
## Steps
1. Scroll up to the top-left corner of this page.
2. Click on the **AzureNamingTool** link to open the root of this repository.
3. In the right menu, select the desired **Release**.
> <br />**NOTE:**<br />
> It is recommended to use the **Latest Stable Release**.<br /><br />
4. Under Assets, select **AzureNamingTool.zip**.
5. Open your **Downloads** folder using File Explorer.
6. Extract the contents of the ZIP archive.

> <br />**NOTE:**<br />
> Validate the project files extracted successfully and match the contents in the GitHub repository.<br /><br />

7. Open a **Command Prompt**.
8. Change the directory to the **AzureNamingTool** folder. For example:

```cmd
cd .\Downloads\AzureNamingTool
```

9. Run the following **Docker command** to build the image:

```cmd
docker build -t azurenamingtool .
```
  
> <br />**NOTE:**<br />
> Ensure the '.' is included in the command<br /><br />
  
10. Create an Azure Container Registry: [Microsoft Docs reference](https://docs.microsoft.com/azure/container-registry/container-registry-get-started-portal#:~:text=%20Quickstart%3A%20Create%20an%20Azure%20container%20registry%20using,must%20log%20in%20to%20the%20registry...%20More%20)
11. Build and publish your image to the Azure Container Registry: [Microsoft Docs reference](https://docs.microsoft.com/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli)
12. Create an Azure Files file share for persistent storage: [Microsoft Docs reference](https://docs.microsoft.com/azure/storage/files/storage-how-to-create-file-share?tabs=azure-portal)
  
  ![FileShare](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/FileShare.png)

13. Create an Azure App Service - Web App: [Microsoft Docs reference](https://docs.microsoft.com/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux)
14. Mount the file share as local storage for the Azure App Service: [Microsoft Docs reference](https://docs.microsoft.com/azure/app-service/configure-connect-to-azure-storage?tabs=portal&pivots=container-linux)
  
  ![MountStorage](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/MountStorage.png)

15. Deploy the image from the Azure Container Registry to the Azure App Service: [Microsoft Docs reference](https://docs.microsoft.com/azure/app-service/deploy-ci-cd-custom-container?tabs=acr&pivots=container-linux)
16. Access the site using your Azure App Service URL.

> **NOTE:**
> It is recommended that you enable authentication on your Container App to prevent unauthorized access. [Authentication and authorization in Azure Container Apps](https://docs.microsoft.com/azure/container-apps/authentication)