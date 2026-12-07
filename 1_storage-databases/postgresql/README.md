# Terraform Template - PostgreSQL Server

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-02-09

----------

> [!WARNING]
> **Historical example; do not deploy.** This configuration targets Azure
> Database for PostgreSQL - Single Server, which retired on March 28, 2025.
> It also contains a self-referencing dependency and is not a Flexible Server
> template. Use [Azure Database for PostgreSQL Flexible Server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/overview)
> and a current provider configuration for new deployments. This sample has not
> been migrated or tested.

> This template contains Terraform configurations to create and manage PostgreSQL Server with dependencies on a Resource Group and other necessary resources. Below is a description of the files and the variables used in this template.

> [!NOTE]
> The PostgreSQL Server depends on the Resource Group. Terraform ensures that these resources are created before PostgreSQL Server by using the `depends_on` argument in the configuration.

<p align="center">
    <img width="550" alt="image" src="https://github.com/user-attachments/assets/d8719c4d-562d-49b6-be67-65acdd1a2116">

</p>

## File Descriptions

- **main.tf**: Contains the main configuration for creating the PostgreSQL Server and the Resource Group that it depends on.
- **variables.tf**: Defines the input variables used in the Terraform configuration.
- **provider.tf**: Configures the provider to interact with the database resources.
- **terraform.tfvars**: Provides default values for the variables defined in `variables.tf`.
- **output.tf**: Defines outputs for the server and database names.

## Variables

Below is a list of variables used in this template, their expected values, types, and examples:

| Variable Name | Description | Type | Example Value |
| --- | --- | --- | --- |
| `resource_group_name` | The name of the Resource Group to associate the PostgreSQL Server with. | string | `"example-resources"` |
| `location` | The region where the Resource Group will be created. | string | `"West US"` |
| `postgresql_server_name` | The name of the PostgreSQL server. | string | `"example-postgresql"` |
| `admin_username` | The administrator login for the PostgreSQL server. | string | `"adminuser"` |
| `admin_password` | The administrator password for the PostgreSQL server. | string | `"P@ssw0rd1234!"` |
| `ssl_enforcement_enabled` | Whether SSL enforcement is enabled. | bool | `true` |
| `subscription_id` | The subscription ID to use for the provider. | string | `"your-subscription-id"` |

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1930-limegreen" alt="Total views">
  <p>Refresh Date: 2026-02-18</p>
</div>
<!-- END BADGE -->
