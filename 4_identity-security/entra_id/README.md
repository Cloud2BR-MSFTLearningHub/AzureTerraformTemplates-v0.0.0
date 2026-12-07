# Terraform Template - Microsoft Entra ID (App)

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-02-09

------------------------------------------

> This template creates a Microsoft Entra ID application registration and can optionally create a service principal and client secret. It does not create an Azure RBAC role assignment.

> [!NOTE]
> No Azure resource group is required for this tenant-level template. Protect Terraform state, which may contain the client secret.

<img width="1898" height="987" alt="image" src="https://github.com/user-attachments/assets/0bb658e3-a617-4132-8d99-c2bd4efe38ca" />

<img width="1326" height="768" alt="image" src="https://github.com/user-attachments/assets/b219e1fd-7c1e-4265-9f71-2bc559af1694" />

## File Descriptions

- **main.tf**: Creates the application registration, optional service principal, and optional client secret.
- **variables.tf**: Defines the input variables used in the Terraform configuration.
- **provider.tf**: Configures the AzureAD provider.
- **terraform.tfvars**: Provides example values for the variables defined in `variables.tf`.
- **outputs.tf**: Defines outputs such as the application client ID, object IDs, and the client secret.

## Variables

Below is a list of variables used in this template, their expected values, types, and examples:

| Variable Name | Description | Type | Example Value |
| --- | --- | --- | --- |
| `app_display_name` | The display name for the Entra ID application registration. | string | `"example-entra-app"` |
| `sign_in_audience` | The Microsoft account types supported for the application. | string | `"AzureADMyOrg"` |
| `application_owners` | Optional set of object IDs to set as owners. If empty, the current principal is used. | set(string) | `["00000000-0000-0000-0000-000000000000"]` |
| `create_service_principal` | Whether to create a service principal for the application. | bool | `true` |
| `use_existing_service_principal` | Import existing service principal linked to the application when present. | bool | `true` |
| `create_client_secret` | Whether to create a client secret (application password). | bool | `true` |
| `client_secret_display_name` | Display name for the client secret. | string | `"terraform-client-secret"` |
| `client_secret_end_date_relative` | Relative duration for which the secret is valid. | string | `"4320h"` |

## Usage

1. Authenticate:

   ```sh
   az login
   ```

2. Initialize, validate and plan:

   ```sh
   terraform init -upgrade
   terraform validate
   terraform plan
   ```

   > Review the optional service principal and client secret settings in `terraform.tfvars`. Azure RBAC assignments require a separate configuration.

3. Apply:

   ```sh
   terraform apply -auto-approve
   ```

> If you need Azure RBAC role assignments, use an AzureRM-based template (requires a subscription context and scope such as a subscription or resource group). These `TF_VAR_*` environment variables are scoped to your current shell session.

> [!NOTE]
>
> - Creating applications, service principals, and secrets requires Microsoft Entra ID permissions (e.g., Application Administrator or appropriate Microsoft Graph application roles).
> - This template does not create Azure resources and does not require a resource group.

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1930-limegreen" alt="Total views">
  <p>Refresh Date: 2026-02-18</p>
</div>
<!-- END BADGE -->
