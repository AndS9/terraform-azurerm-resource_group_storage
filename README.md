# terraform-azurerm-resource_group_storage
Terraform Module for resource group storage

Use this module to create resource group and storage account assign to this group.

## Usage:
```
module "resource_group_storage" {
  source = "AndS9/terraform-azurerm-resource_group_storage/rgs"

  resource_group_name   = "example-resource-group"
  location              = "East US"
  storage_account_name  = "examplestorageacct"
}
```
