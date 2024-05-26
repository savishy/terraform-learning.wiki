## The `tfstate` file

* Terraform maintains all knowledge about state in a state file. This file is used to map real-world to your configuration.
* By default this is saved in the same directory as your Terraform `hcl` files.
* It's a good idea to store these in AWS S3 buckets / Azure Storage blobs.
* ❗ never manually edit this file.

```
rhyme@ip-10-199-8-132:~/tf-lab$ ls
main.tf  terraform.tfstate  terraform.tfstate.backup
```

## `terraform state list`

Outputs the resources it is managing

```
rhyme@ip-10-199-8-132:~/tf-lab$ terraform state list
local_file.games
```

## `.terraform` directory

* Created alongside `hcl` files
* Typically contains Terraform Registry information. Registry is a storage for provider files.
* By default the provider is `registry.terraform.io` but there can be private org-specific registries as well.

```
rhyme@ip-10-199-8-132:~/tf-lab$ ls .terraform
providers
rhyme@ip-10-199-8-132:~/tf-lab$ ls .terraform/providers/
registry.terraform.io
rhyme@ip-10-199-8-132:~/tf-lab$ ls .terraform/providers/registry.terraform.io/
hashicorp
```