# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_genai_hub" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/genai_hub/v1.0.0"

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
| <a name="module_ai_hub"></a> [ai\_hub](#module\_ai\_hub) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_hub | n/a |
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
| <a name="module_outbound_rules"></a> [outbound\_rules](#module\_outbound\_rules) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_ai_outbound_rules | n/a |
| <a name="module_pe_ai_hub"></a> [pe\_ai\_hub](#module\_pe\_ai\_hub) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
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
| [azurerm_application_insights.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/application_insights) | resource |
| [azurerm_cognitive_account.ai_services](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_account) | resource |
| [azurerm_log_analytics_workspace.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace) | resource |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.ai_services_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.ai_services_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.ai_services_storage](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_hub](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_search_data](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_services](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_ai_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_ai_services_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_ai_services_openai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_ai_services_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_sql](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.hub_storage_datalake_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_ai_hub](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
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
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_ai_services_name"></a> [ai\_services\_name](#input\_ai\_services\_name) | Name override for the AI Services (Cognitive Services) account. If empty, auto-generated. | `string` | `""` | no |
| <a name="input_contributor_group_ids"></a> [contributor\_group\_ids](#input\_contributor\_group\_ids) | List of Azure AD group object IDs to grant Contributor access across all hub resources. | `list(string)` | `[]` | no |
| <a name="input_enable_ai_search"></a> [enable\_ai\_search](#input\_enable\_ai\_search) | Deploy an AI Search (vector store) service in the hub resource group. | `bool` | `false` | no |
| <a name="input_enable_sql_database"></a> [enable\_sql\_database](#input\_enable\_sql\_database) | Deploy a SQL database in the hub resource group. | `bool` | `false` | no |
| <a name="input_enable_storage_datalake"></a> [enable\_storage\_datalake](#input\_enable\_storage\_datalake) | Deploy an HNS-enabled (Data Lake Gen2) storage account for Fabric integration. | `bool` | `false` | no |
| <a name="input_network_security"></a> [network\_security](#input\_network\_security) | Network security posture for the hub. | `string` | `"public"` | no |
| <a name="input_outbound_fqdn_rules"></a> [outbound\_fqdn\_rules](#input\_outbound\_fqdn\_rules) | Custom FQDN destinations to allow through the managed network firewall. Only used when network\_security = inbound\_outbound\_safe. | `list(string)` | `[]` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Map of subresource type to existing Private DNS Zone ID. Keys: blob, file, table, queue, dfs, vault, account, searchService, sqlServer, amlworkspace. Missing entries are auto-created. | `map(string)` | `{}` | no |
| <a name="input_reader_group_ids"></a> [reader\_group\_ids](#input\_reader\_group\_ids) | List of Azure AD group object IDs to grant Reader access across all hub resources. | `list(string)` | `[]` | no |
| <a name="input_sql_azuread_administrator"></a> [sql\_azuread\_administrator](#input\_sql\_azuread\_administrator) | Azure AD administrator for the SQL server. Required when enable\_sql\_database = true. | <pre>object({<br/>    login_username              = string<br/>    object_id                   = string<br/>    azuread_authentication_only = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_storage_datalake_pe_subresources"></a> [storage\_datalake\_pe\_subresources](#input\_storage\_datalake\_pe\_subresources) | PE sub-resources for the Data Lake storage account. | `list(string)` | <pre>[<br/>  "blob",<br/>  "dfs"<br/>]</pre> | no |
| <a name="input_storage_pe_subresources"></a> [storage\_pe\_subresources](#input\_storage\_pe\_subresources) | PE sub-resources for the main storage account (e.g. blob, file, table, queue, dfs). | `list(string)` | <pre>[<br/>  "blob"<br/>]</pre> | no |
| <a name="input_subnet_address_prefixes"></a> [subnet\_address\_prefixes](#input\_subnet\_address\_prefixes) | Address prefixes for auto-created PE subnet. | `list(string)` | <pre>[<br/>  "10.0.1.0/24"<br/>]</pre> | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Existing subnet ID for private endpoints. If null, a new subnet is created. | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier controlling SKU sizes, redundancy and SLA. | `string` | `"poc_dev"` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | Address space for auto-created VNet. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | Existing VNet ID. If null, a new VNet is created when network\_security != public. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_search_id"></a> [ai\_search\_id](#output\_ai\_search\_id) | Resource ID of the AI Search service (null if disabled). |
| <a name="output_ai_services_endpoint"></a> [ai\_services\_endpoint](#output\_ai\_services\_endpoint) | Endpoint URL of the AI Services account. |
| <a name="output_ai_services_id"></a> [ai\_services\_id](#output\_ai\_services\_id) | Resource ID of the AI Services (Cognitive Services) account. |
| <a name="output_application_insights_id"></a> [application\_insights\_id](#output\_application\_insights\_id) | Resource ID of the Application Insights instance. |
| <a name="output_hub_id"></a> [hub\_id](#output\_hub\_id) | Resource ID of the AI Hub workspace. |
| <a name="output_hub_name"></a> [hub\_name](#output\_hub\_name) | Name of the AI Hub workspace. |
| <a name="output_hub_principal_id"></a> [hub\_principal\_id](#output\_hub\_principal\_id) | Principal ID of the AI Hub managed identity. |
| <a name="output_hub_workspace_id"></a> [hub\_workspace\_id](#output\_hub\_workspace\_id) | Immutable workspace ID (GUID) of the AI Hub. |
| <a name="output_key_vault_id"></a> [key\_vault\_id](#output\_key\_vault\_id) | Resource ID of the hub key vault. |
| <a name="output_log_analytics_workspace_id"></a> [log\_analytics\_workspace\_id](#output\_log\_analytics\_workspace\_id) | Resource ID of the Log Analytics workspace. |
| <a name="output_resource_group_id"></a> [resource\_group\_id](#output\_resource\_group\_id) | Resource ID of the hub resource group. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the hub resource group. |
| <a name="output_sql_server_fqdn"></a> [sql\_server\_fqdn](#output\_sql\_server\_fqdn) | FQDN of the SQL server (null if disabled). |
| <a name="output_sql_server_id"></a> [sql\_server\_id](#output\_sql\_server\_id) | Resource ID of the SQL server (null if disabled). |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | Resource ID of the hub storage account. |
| <a name="output_storage_datalake_id"></a> [storage\_datalake\_id](#output\_storage\_datalake\_id) | Resource ID of the hub Data Lake storage account (null if disabled). |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-12)

- :twisted_rightwards_arrows:**[PR #63](https://github.com/geral-qempire/terraform-stacks/pull/63)** - feat: GenAI hub and project stacks
- feat: add GenAI hub and project stacks<br><br>Replace legacy stacks with two new stacks for Azure GenAI projects:<br><br>- genai_hub: AI Hub + AI Services + storage + key vault + monitoring,<br>  with optional AI Search, SQL Database, and Data Lake storage.<br>  Supports three network security modes (public, inbound_safe,<br>  inbound_outbound_safe) and three tiers (poc_dev, prod, prod_critical).<br>  All connections use AAD/RBAC auth. Outbound rules auto-generated<br>  for connected resources in locked-down mode.<br><br>- genai_project: AI Project (child of hub via azapi) in separate RG,<br>  with toggleable storage, Data Lake, key vault, AI Search, and SQL.<br>  RBAC auto-wired from project identity to each enabled resource.<br><br>Removed: example_stack, resource_group_stack (superseded).<br>Co-authored-by: Cursor <cursoragent@cursor.com>