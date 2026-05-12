# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_genai_project" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/genai_project/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.6 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | >= 2.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_ai_project"></a> [ai\_project](#module\_ai\_project) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_project | n/a |
| <a name="module_ai_search"></a> [ai\_search](#module\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_search | n/a |
| <a name="module_connection_ai_search"></a> [connection\_ai\_search](#module\_connection\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_sql"></a> [connection\_sql](#module\_connection\_sql) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_storage"></a> [connection\_storage](#module\_connection\_storage) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_storage_datalake"></a> [connection\_storage\_datalake](#module\_connection\_storage\_datalake) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_key_vault"></a> [key\_vault](#module\_key\_vault) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_key_vault | n/a |
| <a name="module_sql_database"></a> [sql\_database](#module\_sql\_database) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_sql_database | n/a |
| <a name="module_storage_account"></a> [storage\_account](#module\_storage\_account) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_storage_account | n/a |
| <a name="module_storage_datalake"></a> [storage\_datalake](#module\_storage\_datalake) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_storage_account | n/a |

## Resources

| Name | Type |
|------|------|
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.project_ai_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_storage_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_hub_workspace_id"></a> [hub\_workspace\_id](#input\_hub\_workspace\_id) | Resource ID of the parent AI Hub workspace. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_enable_ai_search"></a> [enable\_ai\_search](#input\_enable\_ai\_search) | Deploy an AI Search (vector store) service for this project. | `bool` | `false` | no |
| <a name="input_enable_keyvault"></a> [enable\_keyvault](#input\_enable\_keyvault) | Deploy a key vault for this project. | `bool` | `false` | no |
| <a name="input_enable_sql_database"></a> [enable\_sql\_database](#input\_enable\_sql\_database) | Deploy a SQL database for this project. | `bool` | `false` | no |
| <a name="input_enable_storage"></a> [enable\_storage](#input\_enable\_storage) | Deploy a storage account for this project. | `bool` | `false` | no |
| <a name="input_enable_storage_datalake"></a> [enable\_storage\_datalake](#input\_enable\_storage\_datalake) | Deploy an HNS-enabled (Data Lake Gen2) storage account for Fabric integration. | `bool` | `false` | no |
| <a name="input_sql_azuread_administrator"></a> [sql\_azuread\_administrator](#input\_sql\_azuread\_administrator) | Azure AD administrator for the SQL server. Required when enable\_sql\_database = true. | <pre>object({<br/>    login_username              = string<br/>    object_id                   = string<br/>    azuread_authentication_only = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier controlling SKU sizes, redundancy and SLA. | `string` | `"poc_dev"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_search_id"></a> [ai\_search\_id](#output\_ai\_search\_id) | Resource ID of the project AI Search service (null if disabled). |
| <a name="output_key_vault_id"></a> [key\_vault\_id](#output\_key\_vault\_id) | Resource ID of the project key vault (null if disabled). |
| <a name="output_project_id"></a> [project\_id](#output\_project\_id) | Resource ID of the AI Project workspace. |
| <a name="output_project_name"></a> [project\_name](#output\_project\_name) | Name of the AI Project workspace. |
| <a name="output_project_principal_id"></a> [project\_principal\_id](#output\_project\_principal\_id) | Principal ID of the AI Project managed identity. |
| <a name="output_resource_group_id"></a> [resource\_group\_id](#output\_resource\_group\_id) | Resource ID of the project resource group. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the project resource group. |
| <a name="output_sql_server_fqdn"></a> [sql\_server\_fqdn](#output\_sql\_server\_fqdn) | FQDN of the project SQL server (null if disabled). |
| <a name="output_sql_server_id"></a> [sql\_server\_id](#output\_sql\_server\_id) | Resource ID of the project SQL server (null if disabled). |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | Resource ID of the project storage account (null if disabled). |
| <a name="output_storage_datalake_id"></a> [storage\_datalake\_id](#output\_storage\_datalake\_id) | Resource ID of the project Data Lake storage account (null if disabled). |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/geral-qempire/terraform-stacks/pull/63)** - feat: GenAI hub and project stacks
- feat: add GenAI hub and project stacks<br><br>Replace legacy stacks with two new stacks for Azure GenAI projects:<br><br>- genai_hub: AI Hub + AI Services + storage + key vault + monitoring,<br>  with optional AI Search, SQL Database, and Data Lake storage.<br>  Supports three network security modes (public, inbound_safe,<br>  inbound_outbound_safe) and three tiers (poc_dev, prod, prod_critical).<br>  All connections use AAD/RBAC auth. Outbound rules auto-generated<br>  for connected resources in locked-down mode.<br><br>- genai_project: AI Project (child of hub via azapi) in separate RG,<br>  with toggleable storage, Data Lake, key vault, AI Search, and SQL.<br>  RBAC auto-wired from project identity to each enabled resource.<br><br>Removed: example_stack, resource_group_stack (superseded).<br>Co-authored-by: Cursor <cursoragent@cursor.com>