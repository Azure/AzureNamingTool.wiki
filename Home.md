<img src="/mspnp/AzureNamingTool/blob/main/src/wwwroot/images/AzureNamingToolLogo.png?raw=true" alt="Image representing the Azure Naming Tool" title="Azure Naming Tool" height="150"/>

>
>Want to know about the latest news and features? Follow us on Twitter!
>
>![2021 Twitter logo - blue](https://user-images.githubusercontent.com/13591910/199250655-6f60c584-3a47-46af-a161-64908b7894fc.png) [AzureNamingTool](https://twitter.com/azurenamingtool)
>

[Overview](#overview)

[Azure Academy Video](#azure-academy-video)

[Project Structure](#project-structure)

[Installation](#installation)

[Important Notes](#important-notes)

[Pages](#pages)

## Overview

The Azure Naming Tool was created to help administrators define and manage their naming conventions, while providing a simple interface for users to generate compliant Azure resource names. The tool was developed using a naming pattern based on [Microsoft's best practices](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging). Once an administrator has defined the organizational components, users can use the tool to generate names for their desired Azure resources.

**NEW IN VERSION 5.0.0**

- **Azure Tenant Name Validation** - Validate generated names against your Azure tenant to prevent conflicts
- **SQLite Database Support** - Enhanced performance and reliability with built-in migration from file-based storage
- **.NET 10 Framework** - Latest .NET version with improved performance and security
- **Modern Dashboard** - Redesigned UI with intuitive drag-and-drop configuration
- **API V2** - Versioned endpoints with bulk operations and extended capabilities

[View complete release notes](/mspnp/AzureNamingTool/wiki/v5.0.0-Release-Notes)

**Want a deep dive into the tool?**

Check out [Bryan Soltis'](https://github.com/BryanSoltis) blog here: [Deep Diving into the Azure Naming Tool](https://soltisweb.com/blog/detail/2022-12-02-deep-diving-into-the-azure-naming-tool)

## Azure Academy Video
[Dean Cefola](https://github.com/DeanCefola) with [Azure Academy](https://www.youtube.com/c/AzureAcademy) made a great overview video. Click the image below to view the video on installing and configuring the tool as a container.

[![Azure Academy Overview Video](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/AzureAcademyVideo.png)](https://youtu.be/Ztmxx_KhZdE)


## Project Structure

The Azure Naming Tool is a .NET 10 Blazor application with a comprehensive RESTful API. The UI provides an intuitive interface for configuring and generating Azure resource names, with support for drag-and-drop configuration management. The API provides both V1 and V2 endpoints for programmatic access. The application supports SQLite database storage for enhanced performance and reliability, while maintaining backward compatibility with file-based JSON storage. Additionally, the application includes Docker support for deployment as a stand-alone application or container.

### Project Components

* Modern Blazor UI with drag-and-drop configuration
* RESTful API (V1 and V2)
* SQLite database support with JSON file backup
* Azure tenant name validation
* Docker containerization support

## Installation

[Choosing an Installation Option](/mspnp/AzureNamingTool/wiki/Installation)

[Migrating to v5.0.0](/mspnp/AzureNamingTool/wiki/V5.0.0-Migration-Guide)

## Important Notes

The following are important notes about the Azure Naming Tool:

* The application is designed to run as a stand-alone solution with no required internet or Azure connection
* Azure tenant name validation is optional and requires Azure credentials when enabled
* The application can be run as a .NET 10 site or as a Docker container
* The site can be hosted in any environment, including on-premises or in public/private cloud
* The application supports both SQLite database and JSON file storage for configuration
* SQLite is recommended for improved performance and is required for Azure tenant name validation
* The application requires persistent storage for configuration files
* When running as a container, a volume is required to persist data
* The application contains a *repository* folder with default component configuration files
* On deployment, configuration files are copied from the *repository* folder to the *settings* folder
* The Admin interface allows configurations to be reset if needed
* The API requires an API Key for all requests. A default API Key (GUID) is generated on first launch
* The API Key can be updated in the Admin section
* On first launch, the application prompts for the Admin password to be set

  ![Admin Password Prompt](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/AdminPasswordPrompt.png)

## Pages

### Home Page

The Home Page provides an overview of the tool and the components.

![Home Page](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/HomePage.png)

### Configuration

The Configuration Page shows the current Name Generation configuration. This page also provides an Admin section for updating the configuration.

![Configuration Page](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/ConfigurationPage.png)

### Reference

The Reference Page provides examples for each type of Azure resource. The example values do not include any excluded naming components. Optional components are always displayed and are identified below the example. Since unique names are only required at specific scopes, the examples provided are only generated for the scopes above the resource scope: resource group, resource group & region, region, global, subscription, and tenant.

![Reference Page](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/ReferencePage.png)

### Generate

The Generate Page provides a dropdown menu to select an Azure resource. Once a resource is selected, naming component options are provided. Read-only components, like the value for a resource type or organization, cannot be changed. Optional components, if left blank, will be null and not shown in the output. Required components do not allow a null value, and the first value in the array is set as the default.

![Generate Page](/mspnp/AzureNamingTool/blob/main/src/wwwroot/Screenshots/GeneratePage1.png)
