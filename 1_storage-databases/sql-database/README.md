# Terraform Template - Azure SQL Database

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-02-09

----------

> [!IMPORTANT]
> The configured database SKU is hard-coded as `Basic`; the `sku_name` input
> does not change it. The example uses a PowerShell local-exec delay, which
> requires PowerShell on the machine running Terraform and does not guarantee
> service readiness. Protect state and provide a unique administrator
> password securely rather than committing it to variable files.

> This template contains Terraform configurations to create and manage an Azure SQL Database with dependencies on a Resource Group and SQL Server. Below is a description of the files and the variables used in this template.

> [!NOTE]
> The SQL Database depends on the SQL Server and Resource Group. Terraform ensures that these resources are created before the SQL Database by using the `depends_on` argument in the configuration.

<p align="center">
    <img width="550" alt="image" src="https://github.com/user-attachments/assets/0bb33732-1ce5-4768-92ef-7d18aadf5b45">
</p>

## File Descriptions

- **main.tf**: Contains the main configuration for creating the Azure SQL Database and the Resource Group and SQL Server it depends on.
- **variables.tf**: Defines the input variables used in the Terraform configuration.
- **provider.tf**: Configures the Azure provider to interact with Azure resources.
- **terraform.tfvars**: Provides default values for the variables defined in `variables.tf`.
- **output.tf**: Defines the outputs of the Terraform configuration.

## Variables

Below is a list of variables used in this template, their expected values, types, and examples:

| Variable Name | Description | Type | Example Value |
| --- | --- | --- | --- |
| `resource_group_name` | The name of the Azure Resource Group to associate the SQL Database with. | string | `"my-resource-group"` |
| `location` | The Azure region where the Resource Group will be created. | string | `"East US"` |
| `sql_server_name` | The name of the Azure SQL Server to create. | string | `"my-sql-server"` |
| `admin_username` | The administrator login name for the SQL Server. | string | `"adminuser"` |
| `admin_password` | The administrator login password for the SQL Server. Supply securely. | string | `"your-secret"` |
| `sql_database_name` | The name of the Azure SQL Database to create. | string | `"mydatabase"` |
| `sku_name` | Currently unused input; the database SKU is hard-coded to Basic. | string | `"Basic"` |
| `subscription_id` | The Azure subscription ID to use for the AzureRM provider. | string | `"your-subscription-id"` |
| `tags` | A map of tags to assign to the resources. | map | `{ "env": "dev" }` |

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1930-limegreen" alt="Total views">
  <p>Refresh Date: 2026-02-18</p>
</div>
<!-- END BADGE -->
