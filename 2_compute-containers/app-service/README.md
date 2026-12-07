# Terraform Template - Azure App Service

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-02-09

------------------------------------------

> This template contains Terraform configurations to create and manage an Azure App Service with dependencies on a Resource Group and App Service Plan. Below is a description of the files and the variables used in this template.

> [!IMPORTANT]
> The `runtime_stack` input is not used by this sample: the Linux web app has
> an empty `site_config` and does not deploy application code. The Node 14
> value in the example inputs is historical, not a supported-runtime
> recommendation. Configure a currently supported application stack before
> deploying code; see [App Service runtime support](https://learn.microsoft.com/en-us/azure/app-service/configure-language-nodejs).

> [!NOTE]
> The App Service references the Resource Group and App Service Plan, establishing implicit dependencies.

<p align="center">
    <img width="550" alt="image" src="https://github.com/user-attachments/assets/fa963614-5ed4-437f-abb5-b71f248cfcc1">

</p>

## File Descriptions

- **maint.tf**: Contains the main configuration for creating the Azure App Service and the resources it depends on.
- **variables.tf**: Defines the input variables used in the Terraform configuration.
- **provider.tf**: Configures the Azure provider to interact with Azure resources.
- **terraform.tfvars**: Provides default values for the variables defined in `variables.tf`.
- **outputs.tf**: Defines the outputs of the Terraform configuration, such as the App Service name, URL, and associated Resource Group.

## Variables

Below is a list of variables used in this template, their expected values, types, and examples:

| Variable Name | Description | Type | Example Value |
| --- | --- | --- | --- |
| `resource_group_name` | The name of the Azure Resource Group to associate the App Service with. | string | `"my-resource-group"` |
| `location` | The Azure region where the Resource Group will be created. | string | `"East US"` |
| `app_service_plan_name` | The name of the Azure App Service Plan to create. | string | `"my-app-service-plan"` |
| `app_service_name` | The name of the Azure App Service to create. | string | `"my-app-service"` |
| `app_service_sku` | The SKU of the App Service Plan. | string | `"B1"` |
| `runtime_stack` | Historical input, currently unused by the configuration. | string | `"NODE\|14-lts"` |
| `tags` | A map of tags to assign to the resources. | map | `{ "env": "dev" }` |

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1930-limegreen" alt="Total views">
  <p>Refresh Date: 2026-02-18</p>
</div>
<!-- END BADGE -->
