# terraform-provider-ibee (release mirror)

The IBEE Terraform provider moved to **[github.com/IBEE/terraform-provider-ibee](https://github.com/IBEE/terraform-provider-ibee)** and publishes as **`ibee/ibee`** on the Terraform Registry.

This repository only mirrors the signed release files so existing configurations using `source = "devs-ibee/ibee"` keep installing. To switch:

```hcl
terraform {
  required_providers {
    ibee = { source = "ibee/ibee" }
  }
}
```

```bash
terraform state replace-provider registry.terraform.io/devs-ibee/ibee registry.terraform.io/ibee/ibee
terraform init -upgrade
```
