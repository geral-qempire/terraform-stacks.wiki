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
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | >= 2.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_ai_project"></a> [ai\_project](#module\_ai\_project) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_project | n/a |
| <a name="module_ai_search"></a> [ai\_search](#module\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_search | n/a |
| <a name="module_connection_ai_search"></a> [connection\_ai\_search](#module\_connection\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_ai_services"></a> [connection\_ai\_services](#module\_connection\_ai\_services) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_aoai"></a> [connection\_aoai](#module\_connection\_aoai) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_cognitive_default"></a> [connection\_cognitive\_default](#module\_connection\_cognitive\_default) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_sql"></a> [connection\_sql](#module\_connection\_sql) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_storage"></a> [connection\_storage](#module\_connection\_storage) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_connection_storage_datalake"></a> [connection\_storage\_datalake](#module\_connection\_storage\_datalake) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_connection | n/a |
| <a name="module_dns_zones"></a> [dns\_zones](#module\_dns\_zones) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_dns_zone | n/a |
| <a name="module_key_vault"></a> [key\_vault](#module\_key\_vault) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_key_vault | n/a |
| <a name="module_naming"></a> [naming](#module\_naming) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_naming | n/a |
| <a name="module_pe_ai_search"></a> [pe\_ai\_search](#module\_pe\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_ai_services"></a> [pe\_ai\_services](#module\_pe\_ai\_services) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_keyvault"></a> [pe\_keyvault](#module\_pe\_keyvault) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_sql_server"></a> [pe\_sql\_server](#module\_pe\_sql\_server) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_storage"></a> [pe\_storage](#module\_pe\_storage) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_storage_datalake"></a> [pe\_storage\_datalake](#module\_pe\_storage\_datalake) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_sql_database"></a> [sql\_database](#module\_sql\_database) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_sql_database | n/a |
| <a name="module_storage_account"></a> [storage\_account](#module\_storage\_account) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_storage_account | n/a |
| <a name="module_storage_datalake"></a> [storage\_datalake](#module\_storage\_datalake) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_storage_account | n/a |

## Resources

| Name | Type |
|------|------|
| [azapi_resource.pe_outbound_rules](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |
| [azurerm_cognitive_account.ai_services](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_account) | resource |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.ai_services_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.ai_services_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.ai_services_storage](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_project](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_search_data](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_services](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_identity_on_project_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_services_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_services_openai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_ai_services_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.project_storage_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_ai_project](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_ai_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_ai_services](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_subnet.pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_virtual_network.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network) | resource |
| [azapi_resource.hub](https://registry.terraform.io/providers/Azure/azapi/latest/docs/data-sources/resource) | data source |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_hub_workspace_id"></a> [hub\_workspace\_id](#input\_hub\_workspace\_id) | Resource ID of the parent AI Hub workspace. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_contributor_group_ids"></a> [contributor\_group\_ids](#input\_contributor\_group\_ids) | List of Azure AD group object IDs to grant Contributor access across all project resources. | `list(string)` | `[]` | no |
| <a name="input_enable_ai_search"></a> [enable\_ai\_search](#input\_enable\_ai\_search) | Deploy an AI Search (vector store) service for this project. | `bool` | `false` | no |
| <a name="input_enable_ai_services"></a> [enable\_ai\_services](#input\_enable\_ai\_services) | Deploy a Cognitive Services (AI Services) account for this project with OpenAI capabilities. | `bool` | `false` | no |
| <a name="input_enable_keyvault"></a> [enable\_keyvault](#input\_enable\_keyvault) | Deploy a key vault for this project. | `bool` | `false` | no |
| <a name="input_enable_sql_database"></a> [enable\_sql\_database](#input\_enable\_sql\_database) | Deploy a SQL database for this project. | `bool` | `false` | no |
| <a name="input_enable_storage"></a> [enable\_storage](#input\_enable\_storage) | Deploy a storage account for this project. | `bool` | `false` | no |
| <a name="input_enable_storage_datalake"></a> [enable\_storage\_datalake](#input\_enable\_storage\_datalake) | Deploy an HNS-enabled (Data Lake Gen2) storage account for Fabric integration. | `bool` | `false` | no |
| <a name="input_network_security"></a> [network\_security](#input\_network\_security) | Network security posture. Must match the hub's setting to correctly create PE outbound rules. | `string` | `"public"` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Map of subresource type to existing Private DNS Zone ID. Missing entries are auto-created. | `map(string)` | `{}` | no |
| <a name="input_reader_group_ids"></a> [reader\_group\_ids](#input\_reader\_group\_ids) | List of Azure AD group object IDs to grant Reader access across all project resources. | `list(string)` | `[]` | no |
| <a name="input_sql_azuread_administrator"></a> [sql\_azuread\_administrator](#input\_sql\_azuread\_administrator) | Azure AD administrator for the SQL server. Required when enable\_sql\_database = true. | <pre>object({<br/>    login_username              = string<br/>    object_id                   = string<br/>    azuread_authentication_only = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_storage_datalake_pe_subresources"></a> [storage\_datalake\_pe\_subresources](#input\_storage\_datalake\_pe\_subresources) | PE sub-resources for the Data Lake storage account. | `list(string)` | <pre>[<br/>  "blob",<br/>  "dfs"<br/>]</pre> | no |
| <a name="input_storage_pe_subresources"></a> [storage\_pe\_subresources](#input\_storage\_pe\_subresources) | PE sub-resources for the storage account. | `list(string)` | <pre>[<br/>  "blob"<br/>]</pre> | no |
| <a name="input_subnet_address_prefixes"></a> [subnet\_address\_prefixes](#input\_subnet\_address\_prefixes) | Address prefixes for auto-created PE subnet. | `list(string)` | <pre>[<br/>  "10.0.1.0/24"<br/>]</pre> | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Existing subnet ID for private endpoints. If null, a new subnet is created. | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier controlling SKU sizes, redundancy and SLA. | `string` | `"poc_dev"` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | Address space for auto-created VNet. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | Existing VNet ID. If null, a new VNet is created when network\_security != public. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_search_id"></a> [ai\_search\_id](#output\_ai\_search\_id) | Resource ID of the project AI Search service (null if disabled). |
| <a name="output_ai_services_endpoint"></a> [ai\_services\_endpoint](#output\_ai\_services\_endpoint) | Endpoint URL of the project AI Services account (null if disabled). |
| <a name="output_ai_services_id"></a> [ai\_services\_id](#output\_ai\_services\_id) | Resource ID of the project AI Services account (null if disabled). |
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