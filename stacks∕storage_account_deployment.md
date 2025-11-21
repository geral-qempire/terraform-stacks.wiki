# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_storage_account_deployment" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/storage_account_deployment/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.1, < 2.0.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 4.50 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_storage_account_tiers_stack"></a> [storage\_account\_tiers\_stack](#module\_storage\_account\_tiers\_stack) | ../storage_account_tiers | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_applicationCode"></a> [applicationCode](#input\_applicationCode) | Application code associated with the resource | `string` | n/a | yes |
| <a name="input_applicationName"></a> [applicationName](#input\_applicationName) | Application name associated with the resource | `string` | n/a | yes |
| <a name="input_businessUnit"></a> [businessUnit](#input\_businessUnit) | Business unit associated with the resource | `string` | n/a | yes |
| <a name="input_costCenter"></a> [costCenter](#input\_costCenter) | Cost center associated with the resource | `string` | n/a | yes |
| <a name="input_dns_resource_group_name"></a> [dns\_resource\_group\_name](#input\_dns\_resource\_group\_name) | Resource group name containing the Private DNS zones for storage endpoints | `string` | n/a | yes |
| <a name="input_dns_subscription_id"></a> [dns\_subscription\_id](#input\_dns\_subscription\_id) | Subscription ID where Azure Private DNS zones are located | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment label (dev, qua, prd) | `string` | n/a | yes |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Subscription ID for infrastructure resources | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the existing Resource Group where resources will be created | `string` | n/a | yes |
| <a name="input_service_prefix"></a> [service\_prefix](#input\_service\_prefix) | Prefix or name of the project | `string` | n/a | yes |
| <a name="input_subnet_name"></a> [subnet\_name](#input\_subnet\_name) | Subnet name for private endpoints | `string` | n/a | yes |
| <a name="input_action_group_emails"></a> [action\_group\_emails](#input\_action\_group\_emails) | List of email addresses to create an action group for storage account alerts | `list(string)` | `[]` | no |
| <a name="input_action_group_enabled"></a> [action\_group\_enabled](#input\_action\_group\_enabled) | Enable action group creation from emails | `bool` | `true` | no |
| <a name="input_alert_access_principals"></a> [alert\_access\_principals](#input\_alert\_access\_principals) | List of principal objects to receive alert access roles (e.g., BDSO Alert Operator).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_alert_action_group_ids"></a> [alert\_action\_group\_ids](#input\_alert\_action\_group\_ids) | Optional: Existing Action Group IDs to notify for storage account alerts | `list(string)` | `[]` | no |
| <a name="input_allowed_public_ip_addresses"></a> [allowed\_public\_ip\_addresses](#input\_allowed\_public\_ip\_addresses) | List of public IP addresses or IP ranges in CIDR format to allow access from. Only IPv4 addresses are allowed. Used when public\_network\_access\_enabled is true and network\_rules\_default\_action is Deny. | `list(string)` | `[]` | no |
| <a name="input_availability_alert_severity"></a> [availability\_alert\_severity](#input\_availability\_alert\_severity) | Severity of the availability metric alert | `number` | `1` | no |
| <a name="input_availability_alert_threshold"></a> [availability\_alert\_threshold](#input\_availability\_alert\_threshold) | Threshold of the availability metric alert | `number` | `100` | no |
| <a name="input_enable_availability_alert"></a> [enable\_availability\_alert](#input\_enable\_availability\_alert) | Enable the availability metric alert | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_blob"></a> [enable\_private\_endpoint\_blob](#input\_enable\_private\_endpoint\_blob) | Create a private endpoint for blob service | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_dfs"></a> [enable\_private\_endpoint\_dfs](#input\_enable\_private\_endpoint\_dfs) | Create a private endpoint for dfs (Data Lake Gen2) service | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_file"></a> [enable\_private\_endpoint\_file](#input\_enable\_private\_endpoint\_file) | Create a private endpoint for file service | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_queue"></a> [enable\_private\_endpoint\_queue](#input\_enable\_private\_endpoint\_queue) | Create a private endpoint for queue service | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_table"></a> [enable\_private\_endpoint\_table](#input\_enable\_private\_endpoint\_table) | Create a private endpoint for table service | `bool` | `false` | no |
| <a name="input_enable_success_server_latency_alert"></a> [enable\_success\_server\_latency\_alert](#input\_enable\_success\_server\_latency\_alert) | Enable the success server latency metric alert | `bool` | `true` | no |
| <a name="input_enable_used_capacity_alert"></a> [enable\_used\_capacity\_alert](#input\_enable\_used\_capacity\_alert) | Enable the used capacity metric alert | `bool` | `true` | no |
| <a name="input_identity"></a> [identity](#input\_identity) | Managed identity configuration | <pre>object({<br/>    type         = string<br/>    identity_ids = optional(list(string), [])<br/>  })</pre> | <pre>{<br/>  "type": "SystemAssigned"<br/>}</pre> | no |
| <a name="input_lifecycle_tier"></a> [lifecycle\_tier](#input\_lifecycle\_tier) | Lifecycle management tier for base blobs (bronze, silver, custom). | `string` | `"bronze"` | no |
| <a name="input_lifecycle_tier_custom"></a> [lifecycle\_tier\_custom](#input\_lifecycle\_tier\_custom) | Custom lifecycle tier configuration when lifecycle\_tier is set to custom. | <pre>object({<br/>    last_access_time_enabled                  = optional(bool)<br/>    rule_name                                 = optional(string)<br/>    auto_tier_to_hot_from_cool_enabled        = optional(bool)<br/>    tier_to_cool_after_days_since_last_access = optional(number)<br/>    delete_after_days_since_last_access       = optional(number)<br/>    filters_blob_types                        = optional(list(string))<br/>    filters_prefix_match                      = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the deployment | `string` | `"North Europe"` | no |
| <a name="input_parameter_tier"></a> [parameter\_tier](#input\_parameter\_tier) | Parameter tier applied to the storage account (bronze, silver, custom). | `string` | `"bronze"` | no |
| <a name="input_parameter_tier_custom"></a> [parameter\_tier\_custom](#input\_parameter\_tier\_custom) | Custom parameter tier configuration when parameter\_tier is set to custom. | <pre>object({<br/>    account_tier                      = optional(string)<br/>    account_replication_type          = optional(string)<br/>    account_kind                      = optional(string)<br/>    access_tier                       = optional(string)<br/>    public_network_access_enabled     = optional(bool)<br/>    shared_access_key_enabled         = optional(bool)<br/>    infrastructure_encryption_enabled = optional(bool)<br/>    min_tls_version                   = optional(string)<br/>    network_rules_default_action      = optional(string)<br/>    network_rules_bypass              = optional(list(string))<br/>    blob_delete_retention_days        = optional(number)<br/>    container_delete_retention_days   = optional(number)<br/>    allowed_public_ip_addresses       = optional(list(string), [])<br/>  })</pre> | `null` | no |
| <a name="input_read_access_principals"></a> [read\_access\_principals](#input\_read\_access\_principals) | List of principal objects to receive read access roles (Storage Blob/File/Table/Queue Data Reader, Reader).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_success_server_latency_alert_severity"></a> [success\_server\_latency\_alert\_severity](#input\_success\_server\_latency\_alert\_severity) | Severity of the success server latency metric alert | `number` | `2` | no |
| <a name="input_success_server_latency_alert_threshold"></a> [success\_server\_latency\_alert\_threshold](#input\_success\_server\_latency\_alert\_threshold) | Threshold of the success server latency metric alert | `number` | `1000` | no |
| <a name="input_used_capacity_alert_severity"></a> [used\_capacity\_alert\_severity](#input\_used\_capacity\_alert\_severity) | Severity of the used capacity metric alert | `number` | `3` | no |
| <a name="input_used_capacity_alert_threshold"></a> [used\_capacity\_alert\_threshold](#input\_used\_capacity\_alert\_threshold) | Threshold of the used capacity metric alert | `number` | `500000000000000` | no |
| <a name="input_versioning_tier"></a> [versioning\_tier](#input\_versioning\_tier) | Versioning tier applied to blob data (bronze, silver, gold, custom). | `string` | `"bronze"` | no |
| <a name="input_versioning_tier_custom"></a> [versioning\_tier\_custom](#input\_versioning\_tier\_custom) | Custom versioning tier configuration when versioning\_tier is set to custom. | <pre>object({<br/>    versioning_enabled                            = optional(bool)<br/>    rule_name                                     = optional(string)<br/>    delete_after_days_since_creation              = optional(number)<br/>    change_tier_to_cool_after_days_since_creation = optional(number)<br/>    filters_blob_types                            = optional(list(string))<br/>    filters_prefix_match                          = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_vnet_name"></a> [vnet\_name](#input\_vnet\_name) | Virtual Network name for private endpoints. If null, defaults to tech-{environment}-vnet based on environment. | `string` | `null` | no |
| <a name="input_vnet_resource_group_name"></a> [vnet\_resource\_group\_name](#input\_vnet\_resource\_group\_name) | Resource Group name containing the Virtual Network. If null, defaults to tech-net{environment}-ne-rg based on environment. | `string` | `null` | no |
| <a name="input_write_access_principals"></a> [write\_access\_principals](#input\_write\_access\_principals) | List of principal objects to receive write access roles (Storage Blob/File/Table/Queue Data Contributor, Reader).<br/>Each principal object should have:<br/>- `name` (string): Display name for Users/Groups/ServicePrincipals, or resource ID for Managed Identities<br/>- `type` (string): Principal type - "User", "Group", "ServicePrincipal", or "ManagedIdentity" | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-11-21)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/geral-qempire/terraform-stacks/pull/8)** - Add first stacks