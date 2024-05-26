## Requiring Providers

Each provider must declare what providers it uses in a `required_providers` block.

```hcl
terraform {
  required_providers {
    mycloud = {
      source  = "mycorp/mycloud"
      version = "~> 1.0"
    }
  }
}

```

https://developer.hashicorp.com/terraform/language/providers/requirements