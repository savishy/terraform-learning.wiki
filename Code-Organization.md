* A module is a container for multiple resources that are used together.
* Every Terraform configuration has at least one module, known as its root module, which consists of the resources defined in the .tf files in the main working directory.
* Modules are a collection of `tf` and/or `tf.json` files.
* Root Modules can call child modules.

https://developer.hashicorp.com/terraform/language/modules

suggested code organization

```bash
.
├── dev_vars.tfvars
├── main.tf # logic
├── prod_vars.tfvars # separate variable values per environment
└── variables.tf # declare variables


```
