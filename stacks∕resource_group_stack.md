# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stacks_resource_group_stack" {
  source = "git::https://github.com/geral-qempire/terraform-stacks.git?ref=stacks/resource_group_stack/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.10.7 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.38.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.38.1 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_rbac_alert_profile"></a> [rbac\_alert\_profile](#module\_rbac\_alert\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_rbac_read_profile"></a> [rbac\_read\_profile](#module\_rbac\_read\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_rbac_write_profile"></a> [rbac\_write\_profile](#module\_rbac\_write\_profile) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_rbac_profile_assignment/v1.1.0 |
| <a name="module_resource_group_name"></a> [resource\_group\_name](#module\_resource\_group\_name) | git::https://github.com/geral-qempire/terraform-modules.git | modules/az_name_generator/v1.0.0 |

## Resources

| Name | Type |
|------|------|
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_application_code"></a> [application\_code](#input\_application\_code) | Application code tag. | `string` | n/a | yes |
| <a name="input_application_name"></a> [application\_name](#input\_application\_name) | Application name tag. | `string` | n/a | yes |
| <a name="input_business_unit"></a> [business\_unit](#input\_business\_unit) | Business unit tag. | `string` | n/a | yes |
| <a name="input_cost_center"></a> [cost\_center](#input\_cost\_center) | Cost center tag. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment short name (dev, qua, prd, ...). | `string` | n/a | yes |
| <a name="input_infra_subscription_id"></a> [infra\_subscription\_id](#input\_infra\_subscription\_id) | Subscription ID that will host the resource group. | `string` | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Project identifier consumed by the az\_name\_generator module. | `string` | n/a | yes |
| <a name="input_additional_tags"></a> [additional\_tags](#input\_additional\_tags) | Optional extra tags merged into the base tag set. | `map(string)` | `{}` | no |
| <a name="input_alert_access_principals"></a> [alert\_access\_principals](#input\_alert\_access\_principals) | Principals that should receive the BDSO Alert Operator role over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region where the resource group will be created. | `string` | `"North Europe"` | no |
| <a name="input_name_random_postfix"></a> [name\_random\_postfix](#input\_name\_random\_postfix) | Toggle to append a random postfix to the generated resource group name. | `bool` | `false` | no |
| <a name="input_read_access_principals"></a> [read\_access\_principals](#input\_read\_access\_principals) | Principals that should receive Reader over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |
| <a name="input_write_access_principals"></a> [write\_access\_principals](#input\_write\_access\_principals) | Principals that should receive Contributor over the resource group. | <pre>list(object({<br/>    name = string<br/>    type = string<br/>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_generated_name_seed"></a> [generated\_name\_seed](#output\_generated\_name\_seed) | Base name returned by the az\_name\_generator module. |
| <a name="output_rbac_alert_assignment_ids"></a> [rbac\_alert\_assignment\_ids](#output\_rbac\_alert\_assignment\_ids) | Role assignment IDs for the alert profile. |
| <a name="output_rbac_read_assignment_ids"></a> [rbac\_read\_assignment\_ids](#output\_rbac\_read\_assignment\_ids) | Role assignment IDs for the read profile. |
| <a name="output_rbac_write_assignment_ids"></a> [rbac\_write\_assignment\_ids](#output\_rbac\_write\_assignment\_ids) | Role assignment IDs for the write profile. |
| <a name="output_resource_group_id"></a> [resource\_group\_id](#output\_resource\_group\_id) | Resource ID of the deployed resource group. |
| <a name="output_resource_group_location"></a> [resource\_group\_location](#output\_resource\_group\_location) | Azure region where the resource group resides. |
| <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name) | Generated resource group name. |
| <a name="output_resource_group_subscription_id"></a> [resource\_group\_subscription\_id](#output\_resource\_group\_subscription\_id) | Subscription ID hosting the resource group. |
| <a name="output_resource_group_tags"></a> [resource\_group\_tags](#output\_resource\_group\_tags) | Final tag set applied to the resource group. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2025-11-27)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/geral-qempire/terraform-stacks/pull/13)** - feature: update version to match opentofu latest

## `v1.0.2` (2025-11-27)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/geral-qempire/terraform-stacks/pull/12)** - Move files
- Update versions.tf

## `v1.0.1` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/geral-qempire/terraform-stacks/pull/10)** - chore: update local references to tag references

## `v1.0.0` (2025-11-25)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/geral-qempire/terraform-stacks/pull/9)** - feature: add new storage account and resource group stacks