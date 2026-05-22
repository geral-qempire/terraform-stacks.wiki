# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_genai_foundry" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/genai_foundry/v1.0.0"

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
| <a name="requirement_time"></a> [time](#requirement\_time) | >= 0.9 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | >= 2.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_dns_zones"></a> [dns\_zones](#module\_dns\_zones) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_dns_zone | n/a |
| <a name="module_key_vault"></a> [key\_vault](#module\_key\_vault) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_key_vault | n/a |
| <a name="module_naming"></a> [naming](#module\_naming) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_naming | n/a |
| <a name="module_pe_ai_search"></a> [pe\_ai\_search](#module\_pe\_ai\_search) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_cosmosdb"></a> [pe\_cosmosdb](#module\_pe\_cosmosdb) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_foundry"></a> [pe\_foundry](#module\_pe\_foundry) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_keyvault"></a> [pe\_keyvault](#module\_pe\_keyvault) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_pe_storage"></a> [pe\_storage](#module\_pe\_storage) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_private_endpoint | n/a |
| <a name="module_storage_account"></a> [storage\_account](#module\_storage\_account) | git::https://github.com/geral-qempire/terraform-modules.git//modules/az_storage_account | n/a |

## Resources

| Name | Type |
|------|------|
| [azapi_resource.ai_search](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_resource.capability_host](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_resource.foundry](https://registry.terraform.io/providers/Azure/azapi/latest/docs/resources/resource) | resource |
| [azurerm_application_insights.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/application_insights) | resource |
| [azurerm_cosmosdb_account.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cosmosdb_account) | resource |
| [azurerm_cosmosdb_sql_role_assignment.foundry_data_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cosmosdb_sql_role_assignment) | resource |
| [azurerm_log_analytics_workspace.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace) | resource |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.contributor_ai_search_data](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_ai_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_cosmosdb](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_foundry](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.contributor_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_cosmosdb_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_cosmosdb_operator](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_search_index](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_search_service](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.foundry_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_ai_search](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_cosmosdb](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_foundry](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_keyvault_secrets](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.reader_storage_blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_subnet.agent](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_subnet.pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_virtual_network.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | Deployment environment. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Short project identifier used in resource names. | `string` | n/a | yes |
| <a name="input_contributor_group_ids"></a> [contributor\_group\_ids](#input\_contributor\_group\_ids) | List of Azure AD group object IDs to grant Contributor access across all Foundry resources. | `list(string)` | `[]` | no |
| <a name="input_firewall_ip_rules"></a> [firewall\_ip\_rules](#input\_firewall\_ip\_rules) | List of IP addresses or CIDR ranges to allow through the firewall (selected\_networks mode only). | `list(string)` | `[]` | no |
| <a name="input_network_security"></a> [network\_security](#input\_network\_security) | Network security posture for the Foundry account. Maps to the Azure portal inbound access options. | `string` | `"public"` | no |
| <a name="input_private_dns_zone_ids"></a> [private\_dns\_zone\_ids](#input\_private\_dns\_zone\_ids) | Map of subresource type to existing Private DNS Zone ID. Keys: blob, vault, cosmosdb, searchService, cognitiveservices, openai, ai\_services. Missing entries are auto-created. | `map(string)` | `{}` | no |
| <a name="input_reader_group_ids"></a> [reader\_group\_ids](#input\_reader\_group\_ids) | List of Azure AD group object IDs to grant Reader access across all Foundry resources. | `list(string)` | `[]` | no |
| <a name="input_subnet_agent_address_prefixes"></a> [subnet\_agent\_address\_prefixes](#input\_subnet\_agent\_address\_prefixes) | Address prefixes for auto-created agent subnet (min /27, recommended /24). | `list(string)` | <pre>[<br/>  "10.0.2.0/24"<br/>]</pre> | no |
| <a name="input_subnet_id_agent"></a> [subnet\_id\_agent](#input\_subnet\_id\_agent) | Existing subnet ID delegated to Microsoft.App/environments for Agent VNet injection. Required when network\_security != public. | `string` | `null` | no |
| <a name="input_subnet_id_private_endpoint"></a> [subnet\_id\_private\_endpoint](#input\_subnet\_id\_private\_endpoint) | Existing subnet ID for private endpoints. If null, a new subnet is created. | `string` | `null` | no |
| <a name="input_subnet_pe_address_prefixes"></a> [subnet\_pe\_address\_prefixes](#input\_subnet\_pe\_address\_prefixes) | Address prefixes for auto-created private endpoint subnet. | `list(string)` | <pre>[<br/>  "10.0.1.0/24"<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Additional tags to apply to all resources. | `map(string)` | `{}` | no |
| <a name="input_tier"></a> [tier](#input\_tier) | Infrastructure tier controlling SKU sizes, redundancy and SLA. | `string` | `"bronze"` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | Address space for auto-created VNet. | `list(string)` | <pre>[<br/>  "10.0.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | Existing VNet ID. If null, a new VNet is created when network\_security != public. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_search_id"></a> [ai\_search\_id](#output\_ai\_search\_id) | Resource ID of the AI Search service. |
| <a name="output_ai_search_name"></a> [ai\_search\_name](#output\_ai\_search\_name) | Name of the AI Search service. |
| <a name="output_application_insights_id"></a> [application\_insights\_id](#output\_application\_insights\_id) | Resource ID of the Application Insights instance. |
| <a name="output_cosmosdb_endpoint"></a> [cosmosdb\_endpoint](#output\_cosmosdb\_endpoint) | Endpoint URL of the Cosmos DB account. |
| <a name="output_cosmosdb_id"></a> [cosmosdb\_id](#output\_cosmosdb\_id) | Resource ID of the Cosmos DB account. |
| <a name="output_cosmosdb_name"></a> [cosmosdb\_name](#output\_cosmosdb\_name) | Name of the Cosmos DB account. |
| <a name="output_foundry_endpoint"></a> [foundry\_endpoint](#output\_foundry\_endpoint) | Endpoint URL of the Foundry account. |
| <a name="output_foundry_id"></a> [foundry\_id](#output\_foundry\_id) | Resource ID of the Foundry account (CognitiveServices/accounts). |
| <a name="output_foundry_name"></a> [foundry\_name](#output\_foundry\_name) | Name of the Foundry account. |
| <a name="output_foundry_principal_id"></a> [foundry\_principal\_id](#output\_foundry\_principal\_id) | Principal ID of the Foundry account managed identity. |
| <a name="output_key_vault_id"></a> [key\_vault\_id](#output\_key\_vault\_id) | Resource ID of the Key Vault. |
| <a name="output_log_analytics_workspace_id"></a> [log\_analytics\_workspace\_id](#output\_log\_analytics\_workspace\_id) | Resource ID of the Log Analytics workspace. |
| <a name="output_resource_group_id"></a> [resource\_group\_id](#output\_resource\_group\_id) | Resource ID of the Foundry resource group. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Name of the Foundry resource group. |
| <a name="output_storage_account_endpoint"></a> [storage\_account\_endpoint](#output\_storage\_account\_endpoint) | Primary blob endpoint of the Storage Account. |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | Resource ID of the Storage Account. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | Name of the Storage Account. |
| <a name="output_subnet_agent_id"></a> [subnet\_agent\_id](#output\_subnet\_agent\_id) | Resource ID of the agent subnet (null if public mode). |
| <a name="output_subnet_pe_id"></a> [subnet\_pe\_id](#output\_subnet\_pe\_id) | Resource ID of the private endpoint subnet. |
| <a name="output_vnet_id"></a> [vnet\_id](#output\_vnet\_id) | Resource ID of the VNet (null if using existing or public mode). |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-05-22)

- :twisted_rightwards_arrows:**[PR #64](https://github.com/geral-qempire/terraform-stacks/pull/64)** - Add genai_foundry stack for new Microsoft Foundry
- Add genai_foundry stack for new Microsoft Foundry resource model<br><br>Implements the new Foundry stack using AzAPI provider with<br>Microsoft.CognitiveServices/accounts (replacing legacy AI Hub).<br><br>Resources deployed:<br>- Foundry resource with allowProjectManagement and VNet injection<br>- Account-level Capability Host for Agent APIs<br>- Key Vault, Storage Account, Cosmos DB, AI Search (BYO resources)<br>- Application Insights + Log Analytics<br><br>Key features:<br>- Three networking modes: public, selected_networks, disabled<br>- VNet injection for Agent APIs (delegated subnet to Microsoft.App/environments)<br>- Managed identities preferred (Storage keys disabled, Cosmos DB local auth disabled)<br>- Cosmos DB SQL role assignment for data plane access<br>- Bronze/silver/gold tier presets<br><br>Co-authored-by: Cursor <cursoragent@cursor.com>