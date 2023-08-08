* [Choosing an Installation Option](/mspnp/AzureNamingTool/wiki/Installation)
* [Overview]($overview)
* [Steps](#steps)

## Overview
This process will allow you to deploy the Azure Naming Tool from GitHub Packages.

## Steps
1. Scroll up to the top, left corner of this page.
2. Click on the **AzureNamingTool** link to open the root of this repository.
3. In the right menu, select the desired **Package**.
> <br />**NOTE:**<br />
> It is recommended to use the **Latest Stable Release**.<br /><br />
4. Copy the **Install from the command line** command
4. On your local machine, create an empty folder for the installation
5. Open a **Command Prompt** in the extracted folder
6. Run the copied command to pull the image:

```cmd
docker pull ghcr.io/mspnp/azurenamingtool:sha256-d77d5331267c8c579d3f0b54279ddfa6b19a4084f44b7687d77493504716cf79.sig
```

7. Run the following **Docker command** to build the image:

```cmd
docker build -t azurenamingtool .
```
  
> <br />**NOTE:**<br />
> Ensure the '.' is included in the command<br /><br />


8. Run the following **Docker command** to create a new container and mount a new volume:

```cmd
docker run -d -p 8081:80 --mount source=azurenamingtoolvol,target=/app/settings azurenamingtool:latest
```

> <br />**NOTES:**  <br />
> * Substitute 8081 for any port not in use on your machine
> * You may see warnings in the command prompt regarding DataProtection and keys. These indicate that the keys are not persisted and are only local to the container instance.<br /><br />

9. Access the site using the following URL: *http://localhost:8081*
  
> <br />**NOTE:**<br />
> Substitute 8081 for the port you used in the docker run command<br /><br />