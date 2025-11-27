# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_storage_account_stack" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/storage_account_stack/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.10.7 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | >= 1.13.1 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.38.1 |
| <a name="requirement_random"></a> [random](#requirement\_random) | >= 3.6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.38.1 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_golden_signal_action_group"></a> [golden\_signal\_action\_group](#module\_golden\_signal\_action\_group) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_action_group_map/v1.1.0 |
| <a name="module_golden_signal_action_group_name"></a> [golden\_signal\_action\_group\_name](#module\_golden\_signal\_action\_group\_name) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_name_generator/v1.0.0 |
| <a name="module_private_endpoint_names"></a> [private\_endpoint\_names](#module\_private\_endpoint\_names) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_name_generator/v1.0.0 |
| <a name="module_private_endpoints"></a> [private\_endpoints](#module\_private\_endpoints) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_private_endpoint/v1.0.0 |
| <a name="module_rbac_alert_profile"></a> [rbac\_alert\_profile](#module\_rbac\_alert\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_rbac_read_profile"></a> [rbac\_read\_profile](#module\_rbac\_read\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_rbac_write_profile"></a> [rbac\_write\_profile](#module\_rbac\_write\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_storage_account"></a> [storage\_account](#module\_storage\_account) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_storage_account/v1.0.0 |
| <a name="module_storage_account_name"></a> [storage\_account\_name](#module\_storage\_account\_name) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_name_generator/v1.0.0 |

## Resources

| Name | Type |
|------|------|
| [azurerm_monitor_metric_alert.golden_signal](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_metric_alert) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_application_code"></a> [application\_code](#input\_application\_code) | Application code tag. | `string` | n/a | yes |
| <a name="input_application_name"></a> [application\_name](#input\_application\_name) | Application name tag. | `string` | n/a | yes |
| <a name="input_business_unit"></a> [business\_unit](#input\_business\_unit) | Business unit tag. | `string` | n/a | yes |
| <a name="input_cost_center"></a> [cost\_center](#input\_cost\_center) | Cost center tag. | `string` | n/a | yes |
| <a name="input_dns_resource_group_name"></a> [dns\_resource\_group\_name](#input\_dns\_resource\_group\_name) | Resource group that contains the Azure Private DNS zones. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment short name (dev, qua, prd, ...). | `string` | n/a | yes |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Subscription ID that hosts the storage account. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Project name fed into the name generator. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Existing resource group that hosts the storage account. | `string` | n/a | yes |
| <a name="input_additional_tags"></a> [additional\_tags](#input\_additional\_tags) | Optional extra tags merged into the default tag set. | `map(string)` | `{}` | no |
| <a name="input_alert_access_principals"></a> [alert\_access\_principals](#input\_alert\_access\_principals) | List of principal descriptors that should receive alert access (BDSO Alert Operator) over the deployed monitor alerts. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_allowed_ip_addresses"></a> [allowed\_ip\_addresses](#input\_allowed\_ip\_addresses) | Public IPv4 addresses allowed through the firewall. Empty list disables public network access entirely. | `list(string)` | `[]` | no |
| <a name="input_dns_subscription_id"></a> [dns\_subscription\_id](#input\_dns\_subscription\_id) | Subscription ID that hosts the private DNS zones. Falls back to infra subscription if null. | `string` | `null` | no |
| <a name="input_enable_base_alerts"></a> [enable\_base\_alerts](#input\_enable\_base\_alerts) | Toggle core storage account level alerts (availability, capacity, ingress/egress). | `bool` | `true` | no |
| <a name="input_enable_blob_alerts"></a> [enable\_blob\_alerts](#input\_enable\_blob\_alerts) | Toggle blob service specific alerts (capacity, latency). | `bool` | `true` | no |
| <a name="input_enable_file_alerts"></a> [enable\_file\_alerts](#input\_enable\_file\_alerts) | Toggle file service specific alerts (availability, throttling, capacity, governance). | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_blob"></a> [enable\_private\_endpoint\_blob](#input\_enable\_private\_endpoint\_blob) | Create a private endpoint for the Blob subresource. | `bool` | `true` | no |
| <a name="input_enable_private_endpoint_file"></a> [enable\_private\_endpoint\_file](#input\_enable\_private\_endpoint\_file) | Create a private endpoint for the File subresource. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_queue"></a> [enable\_private\_endpoint\_queue](#input\_enable\_private\_endpoint\_queue) | Create a private endpoint for the Queue subresource. | `bool` | `false` | no |
| <a name="input_enable_private_endpoint_table"></a> [enable\_private\_endpoint\_table](#input\_enable\_private\_endpoint\_table) | Create a private endpoint for the Table subresource. | `bool` | `false` | no |
| <a name="input_enable_queue_alerts"></a> [enable\_queue\_alerts](#input\_enable\_queue\_alerts) | Toggle queue service specific alerts (capacity, backlog, governance). | `bool` | `false` | no |
| <a name="input_golden_signal_action_group_ids"></a> [golden\_signal\_action\_group\_ids](#input\_golden\_signal\_action\_group\_ids) | Optional extra action group IDs that should be invoked by every golden signal alert. | `list(string)` | `[]` | no |
| <a name="input_golden_signal_alert_emails"></a> [golden\_signal\_alert\_emails](#input\_golden\_signal\_alert\_emails) | Map of action group receivers (key = alias, value = email). When non-empty we create a dedicated action group. | `map(string)` | `{}` | no |
| <a name="input_golden_signal_alert_overrides"></a> [golden\_signal\_alert\_overrides](#input\_golden\_signal\_alert\_overrides) | Per alert override map keyed by the alert slug (e.g., account\_availability) allowing enabled/severity/threshold customization. Setting an override entry will force the alert to be deployed even if its surface toggle is off. | <pre>map(object({<br/>    enabled   = optional(bool)<br/>    severity  = optional(number)<br/>    threshold = optional(number)<br/>  }))</pre> | `{}` | no |
| <a name="input_identity"></a> [identity](#input\_identity) | Managed identity configuration passed directly to az\_storage\_account. | <pre>object({<br/>    type         = string<br/>    identity_ids = optional(list(string), [])<br/>  })</pre> | <pre>{<br/>  "type": "SystemAssigned"<br/>}</pre> | no |
| <a name="input_lifecycle_prefix_match"></a> [lifecycle\_prefix\_match](#input\_lifecycle\_prefix\_match) | Optional list of prefixes to scope lifecycle policies to specific containers/folders. | `list(string)` | `[]` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region for all resources. | `string` | `"North Europe"` | no |
| <a name="input_name_random_postfix"></a> [name\_random\_postfix](#input\_name\_random\_postfix) | Sets whether generated names include a random numeric postfix. | `bool` | `false` | no |
| <a name="input_network_rules_bypass"></a> [network\_rules\_bypass](#input\_network\_rules\_bypass) | Services that bypass the network rules. | `list(string)` | <pre>[<br/>  "AzureServices"<br/>]</pre> | no |
| <a name="input_org_code"></a> [org\_code](#input\_org\_code) | Optional organization code appended to generated resource names. | `string` | `null` | no |
| <a name="input_private_dns_zone_overrides"></a> [private\_dns\_zone\_overrides](#input\_private\_dns\_zone\_overrides) | Optional override per service (blob/file/queue/table) for private DNS zone names. | `map(list(string))` | `{}` | no |
| <a name="input_private_endpoint_location"></a> [private\_endpoint\_location](#input\_private\_endpoint\_location) | Optional location override for private endpoints. Defaults to storage account location when blank. | `string` | `""` | no |
| <a name="input_private_endpoint_subnet_id"></a> [private\_endpoint\_subnet\_id](#input\_private\_endpoint\_subnet\_id) | Subnet ID used by every private endpoint. Optional when subnet details are provided. | `string` | `null` | no |
| <a name="input_private_endpoint_subnet_name"></a> [private\_endpoint\_subnet\_name](#input\_private\_endpoint\_subnet\_name) | Subnet name used to resolve the private endpoint subnet when subnet\_id is null. | `string` | `null` | no |
| <a name="input_private_endpoint_virtual_network_name"></a> [private\_endpoint\_virtual\_network\_name](#input\_private\_endpoint\_virtual\_network\_name) | Virtual network name that hosts the private endpoint subnet (required when using name-based lookup). | `string` | `null` | no |
| <a name="input_private_endpoint_virtual_network_resource_group_name"></a> [private\_endpoint\_virtual\_network\_resource\_group\_name](#input\_private\_endpoint\_virtual\_network\_resource\_group\_name) | Resource group containing the virtual network (defaults to resource\_group\_name when unset). | `string` | `null` | no |
| <a name="input_read_access_principals"></a> [read\_access\_principals](#input\_read\_access\_principals) | List of principal descriptors that should receive the read profile. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_smart_lifecycle_override"></a> [smart\_lifecycle\_override](#input\_smart\_lifecycle\_override) | Custom lifecycle movement schedule used when smart\_lifecycle\_tier is override. Optional fields allow archive tiering and deletion. | <pre>object({<br/>    hot_to_cool_days    = number<br/>    cool_to_cold_days   = number<br/>    cold_to_archive_days = optional(number)<br/>    delete_after_days   = optional(number)<br/>  })</pre> | `null` | no |
| <a name="input_smart_lifecycle_tier"></a> [smart\_lifecycle\_tier](#input\_smart\_lifecycle\_tier) | Lifecycle automation tier (off, on, override). | `string` | `"off"` | no |
| <a name="input_storage_tier"></a> [storage\_tier](#input\_storage\_tier) | Applies predefined storage posture for replication + retention (bronze, silver, gold, plat, diamond, override). | `string` | `"bronze"` | no |
| <a name="input_storage_tier_override"></a> [storage\_tier\_override](#input\_storage\_tier\_override) | Customizes the storage tier baseline when storage\_tier equals override. | <pre>object({<br/>    account_tier                      = optional(string)<br/>    account_kind                      = optional(string)<br/>    access_tier                       = optional(string)<br/>    account_replication_type          = optional(string)<br/>    blob_delete_retention_days        = optional(number)<br/>    container_delete_retention_days   = optional(number)<br/>    enable_geo_priority_replication   = optional(bool)<br/>    min_tls_version                   = optional(string)<br/>    shared_access_key_enabled         = optional(bool)<br/>    infrastructure_encryption_enabled = optional(bool)<br/>    network_rules_bypass              = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_versioning_tier"></a> [versioning\_tier](#input\_versioning\_tier) | Applies predefined versioning retention policy (bronze, silver, gold, platinum, diamond, override). | `string` | `"bronze"` | no |
| <a name="input_versioning_tier_override"></a> [versioning\_tier\_override](#input\_versioning\_tier\_override) | Customizes the versioning tier baseline when versioning\_tier equals override. | <pre>object({<br/>    versioning_enabled                            = optional(bool)<br/>    delete_after_days_since_creation              = optional(number)<br/>    change_tier_to_cool_after_days_since_creation = optional(number)<br/>    rule_name                                     = optional(string)<br/>    filters_blob_types                            = optional(list(string))<br/>    filters_prefix_match                          = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_write_access_principals"></a> [write\_access\_principals](#input\_write\_access\_principals) | List of principal descriptors that should receive the write profile. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_generated_name_seed"></a> [generated\_name\_seed](#output\_generated\_name\_seed) | Base name returned by the az\_name\_generator module. |
| <a name="output_golden_signal_action_group_id"></a> [golden\_signal\_action\_group\_id](#output\_golden\_signal\_action\_group\_id) | ID of the managed golden signal action group when created. |
| <a name="output_golden_signal_action_group_ids"></a> [golden\_signal\_action\_group\_ids](#output\_golden\_signal\_action\_group\_ids) | List of action group IDs attached to the golden signal alerts (managed + user supplied). |
| <a name="output_golden_signal_alerts"></a> [golden\_signal\_alerts](#output\_golden\_signal\_alerts) | Map of golden signal alerts keyed by slug with IDs and applied settings. |
| <a name="output_private_endpoint_ids"></a> [private\_endpoint\_ids](#output\_private\_endpoint\_ids) | Map of private endpoint IDs keyed by storage subresource. |
| <a name="output_rbac_alert_assignment_ids"></a> [rbac\_alert\_assignment\_ids](#output\_rbac\_alert\_assignment\_ids) | Role assignment IDs for the alert access profile. |
| <a name="output_rbac_read_assignment_ids"></a> [rbac\_read\_assignment\_ids](#output\_rbac\_read\_assignment\_ids) | Role assignment IDs for the read profile. |
| <a name="output_rbac_write_assignment_ids"></a> [rbac\_write\_assignment\_ids](#output\_rbac\_write\_assignment\_ids) | Role assignment IDs for the write profile. |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | Resource ID of the deployed storage account. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | Name of the deployed storage account. |
| <a name="output_storage_account_primary_endpoints"></a> [storage\_account\_primary\_endpoints](#output\_storage\_account\_primary\_endpoints) | Primary service endpoints for the storage account. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2025-11-27)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/geral-qempire/terraform-stacks/pull/13)** - feature: update version to match opentofu latest

## `v1.0.1` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/geral-qempire/terraform-stacks/pull/10)** - chore: update local references to tag references

## `v1.0.0` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-stacks/pull/9)** - feature: add new storage account and resource group stacks