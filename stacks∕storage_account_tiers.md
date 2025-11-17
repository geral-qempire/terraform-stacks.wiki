# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_storage_account_tiers" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/storage_account_tiers/v1.0.3"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Storage Account Tiers Template
- Deploys Storage Accounts with pre-configured tier settings
- Configures RBAC profiles for tech leads and developers
- Enables private endpoints and default alerts

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.38.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.38.1 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_action_group"></a> [action\_group](#module\_action\_group) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_action_group_map/v1.0.0 |
| <a name="module_rbac_alert_access"></a> [rbac\_alert\_access](#module\_rbac\_alert\_access) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.0.1 |
| <a name="module_rbac_read_access"></a> [rbac\_read\_access](#module\_rbac\_read\_access) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.0.1 |
| <a name="module_rbac_write_access"></a> [rbac\_write\_access](#module\_rbac\_write\_access) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.0.1 |
| <a name="module_region_abbreviations"></a> [region\_abbreviations](#module\_region\_abbreviations) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_region_abbreviations/v1.0.0 |
| <a name="module_storage_account"></a> [storage\_account](#module\_storage\_account) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_storage_account/v1.0.0 |

## Resources

| Name | Type |
|------|------|
| [azurerm_storage_management_policy.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_management_policy) | resource |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/resource_group) | data source |
| [azurerm_subnet.private_endpoints](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/subnet) | data source |
| [azurerm_virtual_network.private_endpoints](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/virtual_network) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_applicationCode"></a> [applicationCode](#input\_applicationCode) | Application code associated with the resource. | `string` | n/a | yes |
| <a name="input_applicationName"></a> [applicationName](#input\_applicationName) | Application name associated with the resource. | `string` | n/a | yes |
| <a name="input_businessUnit"></a> [businessUnit](#input\_businessUnit) | Business unit associated with the resource. | `string` | n/a | yes |
| <a name="input_costCenter"></a> [costCenter](#input\_costCenter) | Cost center associated with the resource. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment label (dev, qua, prd). Used for naming where upstream modules require it. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the existing Resource Group where resources will be created. | `string` | n/a | yes |
| <a name="input_service_prefix"></a> [service\_prefix](#input\_service\_prefix) | Prefix or name of the project | `string` | n/a | yes |
| <a name="input_action_group_emails"></a> [action\_group\_emails](#input\_action\_group\_emails) | List of email addresses to create an action group for storage account alerts. If provided, an action group will be created automatically. | `list(string)` | `[]` | no |
| <a name="input_alert_access_principals"></a> [alert\_access\_principals](#input\_alert\_access\_principals) | List of principal objects to receive alert access roles (e.g., BDSO Alert Operator).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_alert_action_group_ids"></a> [alert\_action\_group\_ids](#input\_alert\_action\_group\_ids) | Optional: Existing Action Group IDs to notify for storage account alerts (availability, latency, capacity). If action\_group\_emails is provided, this will be ignored. | `list(string)` | `[]` | no |
| <a name="input_availability_alert_severity"></a> [availability\_alert\_severity](#input\_availability\_alert\_severity) | Availability alert severity (0-4). Matches az\_storage\_account\_v2 default of 1. | `number` | `1` | no |
| <a name="input_availability_alert_threshold"></a> [availability\_alert\_threshold](#input\_availability\_alert\_threshold) | Availability alert threshold percentage. Matches az\_storage\_account\_v2 default of 100. | `number` | `100` | no |
| <a name="input_dns_hub_resource_group_name"></a> [dns\_hub\_resource\_group\_name](#input\_dns\_hub\_resource\_group\_name) | Resource group name containing the Private DNS zones for storage endpoints. | `string` | `"rg-ne-dns"` | no |
| <a name="input_dns_subscription_id"></a> [dns\_subscription\_id](#input\_dns\_subscription\_id) | Subscription Id where the Azure Private DNS zones are located | `string` | `null` | no |
| <a name="input_enable_availability_alert"></a> [enable\_availability\_alert](#input\_enable\_availability\_alert) | Enable the availability metric alert. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_blob"></a> [enable\_private\_endpoint\_blob](#input\_enable\_private\_endpoint\_blob) | Create a private endpoint for blob service. | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_dfs"></a> [enable\_private\_endpoint\_dfs](#input\_enable\_private\_endpoint\_dfs) | Create a private endpoint for dfs (Data Lake Gen2) service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_file"></a> [enable\_private\_endpoint\_file](#input\_enable\_private\_endpoint\_file) | Create a private endpoint for file service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_queue"></a> [enable\_private\_endpoint\_queue](#input\_enable\_private\_endpoint\_queue) | Create a private endpoint for queue service. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_table"></a> [enable\_private\_endpoint\_table](#input\_enable\_private\_endpoint\_table) | Create a private endpoint for table service. | `bool` | `false` | no |
| <a name="input_enable_success_server_latency_alert"></a> [enable\_success\_server\_latency\_alert](#input\_enable\_success\_server\_latency\_alert) | Enable the success server latency metric alert. | `bool` | `false` | no |
| <a name="input_enable_used_capacity_alert"></a> [enable\_used\_capacity\_alert](#input\_enable\_used\_capacity\_alert) | Enable the used capacity metric alert. | `bool` | `false` | no |
| <a name="input_identity"></a> [identity](#input\_identity) | Managed identity configuration. Possible types: SystemAssigned, UserAssigned, or SystemAssigned, UserAssigned. | <pre>object({<br/>    type         = string<br/>    identity_ids = optional(list(string), [])<br/>  })</pre> | <pre>{<br/>  "type": "SystemAssigned"<br/>}</pre> | no |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Subscription ID for infrastructure resources. If null, defaults to environment-based subscription IDs. | `string` | `null` | no |
| <a name="input_lifecycle_tier"></a> [lifecycle\_tier](#input\_lifecycle\_tier) | Lifecycle management tier applied to base blobs. Valid options: bronze, silver, custom. | `string` | `"bronze"` | no |
| <a name="input_lifecycle_tier_custom"></a> [lifecycle\_tier\_custom](#input\_lifecycle\_tier\_custom) | Override lifecycle management behaviour when lifecycle\_tier is custom. Fields omitted fall back to the bronze defaults. | <pre>object({<br/>    last_access_time_enabled                  = optional(bool)<br/>    rule_name                                 = optional(string)<br/>    auto_tier_to_hot_from_cool_enabled        = optional(bool)<br/>    tier_to_cool_after_days_since_last_access = optional(number)<br/>    delete_after_days_since_last_access       = optional(number)<br/>    filters_blob_types                        = optional(list(string))<br/>    filters_prefix_match                      = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the deployment. | `string` | `"North Europe"` | no |
| <a name="input_parameter_tier"></a> [parameter\_tier](#input\_parameter\_tier) | Parameter tier applied to the storage account (replication, networking posture, defaults). Valid options: bronze, silver, custom. | `string` | `"bronze"` | no |
| <a name="input_parameter_tier_custom"></a> [parameter\_tier\_custom](#input\_parameter\_tier\_custom) | Override baseline account settings when parameter\_tier is custom. Fields omitted fall back to the bronze defaults. | <pre>object({<br/>    account_tier                      = optional(string)<br/>    account_replication_type          = optional(string)<br/>    account_kind                      = optional(string)<br/>    access_tier                       = optional(string)<br/>    public_network_access_enabled     = optional(bool)<br/>    shared_access_key_enabled         = optional(bool)<br/>    infrastructure_encryption_enabled = optional(bool)<br/>    min_tls_version                   = optional(string)<br/>    network_rules_default_action      = optional(string)<br/>    network_rules_bypass              = optional(list(string))<br/>    blob_delete_retention_days        = optional(number)<br/>    container_delete_retention_days   = optional(number)<br/>  })</pre> | `null` | no |
| <a name="input_read_access_principals"></a> [read\_access\_principals](#input\_read\_access\_principals) | List of principal objects to receive read access roles (Storage Blob/File/Table/Queue Data Reader, Reader).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_subnet_name"></a> [subnet\_name](#input\_subnet\_name) | Subnet name for private endpoints. | `string` | `"tech-infra-snet"` | no |
| <a name="input_success_server_latency_alert_severity"></a> [success\_server\_latency\_alert\_severity](#input\_success\_server\_latency\_alert\_severity) | Success server latency alert severity (0-4). Matches az\_storage\_account\_v2 default of 2. | `number` | `2` | no |
| <a name="input_success_server_latency_alert_threshold"></a> [success\_server\_latency\_alert\_threshold](#input\_success\_server\_latency\_alert\_threshold) | Success server latency alert threshold in milliseconds. Matches az\_storage\_account\_v2 default of 1000. | `number` | `1000` | no |
| <a name="input_used_capacity_alert_severity"></a> [used\_capacity\_alert\_severity](#input\_used\_capacity\_alert\_severity) | Used capacity alert severity (0-4). Matches az\_storage\_account\_v2 default of 3. | `number` | `3` | no |
| <a name="input_used_capacity_alert_threshold"></a> [used\_capacity\_alert\_threshold](#input\_used\_capacity\_alert\_threshold) | Used capacity alert threshold in bytes. Matches az\_storage\_account\_v2 default of 5e+14. | `number` | `500000000000000` | no |
| <a name="input_versioning_tier"></a> [versioning\_tier](#input\_versioning\_tier) | Versioning tier applied to blob data. Valid options: bronze, silver, gold, custom. | `string` | `"bronze"` | no |
| <a name="input_versioning_tier_custom"></a> [versioning\_tier\_custom](#input\_versioning\_tier\_custom) | Override versioning behaviour when versioning\_tier is custom. Fields omitted fall back to the bronze defaults. | <pre>object({<br/>    versioning_enabled                            = optional(bool)<br/>    rule_name                                     = optional(string)<br/>    delete_after_days_since_creation              = optional(number)<br/>    change_tier_to_cool_after_days_since_creation = optional(number)<br/>    filters_blob_types                            = optional(list(string))<br/>    filters_prefix_match                          = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_vnet_name"></a> [vnet\_name](#input\_vnet\_name) | Virtual Network name for private endpoints. If null, defaults to tech-{environment}-vnet based on environment. | `string` | `null` | no |
| <a name="input_vnet_resource_group_name"></a> [vnet\_resource\_group\_name](#input\_vnet\_resource\_group\_name) | Resource Group name containing the Virtual Network. If null, defaults to tech-net{environment}-ne-rg based on environment. | `string` | `null` | no |
| <a name="input_write_access_principals"></a> [write\_access\_principals](#input\_write\_access\_principals) | List of principal objects to receive write access roles (Storage Blob/File/Table/Queue Data Contributor, Reader).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_action_group_id"></a> [action\_group\_id](#output\_action\_group\_id) | The ID of the created Action Group (if action\_group\_emails was provided). |
| <a name="output_action_group_name"></a> [action\_group\_name](#output\_action\_group\_name) | The Name of the created Action Group (if action\_group\_emails was provided). |
| <a name="output_availability_alert_id"></a> [availability\_alert\_id](#output\_availability\_alert\_id) | Resource ID of the availability metric alert (null if disabled). |
| <a name="output_lifecycle_tier"></a> [lifecycle\_tier](#output\_lifecycle\_tier) | The lifecycle tier applied to this storage account. |
| <a name="output_lifecycle_tier_config"></a> [lifecycle\_tier\_config](#output\_lifecycle\_tier\_config) | Resolved lifecycle tier configuration. |
| <a name="output_parameter_tier"></a> [parameter\_tier](#output\_parameter\_tier) | The parameter tier applied to this storage account. |
| <a name="output_parameter_tier_config"></a> [parameter\_tier\_config](#output\_parameter\_tier\_config) | Resolved parameter tier configuration. |
| <a name="output_private_endpoint_blob_id"></a> [private\_endpoint\_blob\_id](#output\_private\_endpoint\_blob\_id) | The ID of the Blob private endpoint. |
| <a name="output_private_endpoint_file_id"></a> [private\_endpoint\_file\_id](#output\_private\_endpoint\_file\_id) | The ID of the File private endpoint. |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | The ID of the Storage Account. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | The Name of the Storage Account. |
| <a name="output_storage_account_primary_blob_endpoint"></a> [storage\_account\_primary\_blob\_endpoint](#output\_storage\_account\_primary\_blob\_endpoint) | Primary Blob service endpoint for the Storage Account. |
| <a name="output_success_server_latency_alert_id"></a> [success\_server\_latency\_alert\_id](#output\_success\_server\_latency\_alert\_id) | Resource ID of the success server latency metric alert (null if disabled). |
| <a name="output_used_capacity_alert_id"></a> [used\_capacity\_alert\_id](#output\_used\_capacity\_alert\_id) | Resource ID of the used capacity metric alert (null if disabled). |
| <a name="output_versioning_tier"></a> [versioning\_tier](#output\_versioning\_tier) | The versioning tier applied to this storage account. |
| <a name="output_versioning_tier_config"></a> [versioning\_tier\_config](#output\_versioning\_tier\_config) | Resolved versioning tier configuration. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.3` (2025-11-17)

- :twisted_rightwards_arrows:**[PR #5](https://github.com/geral-qempire/terraform-stacks/pull/5)** - Dev
- fix(storage_account_tier): fix the module references
- fix(storage_account_tiers): Fix storage account module references

## `v1.0.2` (2025-11-17)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/geral-qempire/terraform-stacks/pull/3)** - fix(storage_account_tiers): Fix module references.

## `v1.0.1` (2025-11-17)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/geral-qempire/terraform-stacks/pull/2)** - fix(storage_account_tiers): point modules at tagged releasesUpdate mo…
- fix(storage_account_tiers): point modules at tagged releasesUpdate module tag references

## `v1.0.0` (2025-11-17)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/geral-qempire/terraform-stacks/pull/1)** - feat(storage_account_tiers): add storage_account_tiers stack