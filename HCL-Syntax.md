# Variables

> The standard is to store variables in a `variables.tf` file.

## Input Variables
* Equivalent to function arguments
* Parameters for a Terraform module


```hcl
# Declared in "variable" block.
variable "filename" {
        default = "/home/rhyme/game.txt"
        type = string
}

# Use variables by prefixing with "var".
resource "local_file" "games" {
        filename = var.filename
        sensitive_content = "fifa2021"
        file_permission = "0755"
}
~                                                                                  
~
```

## Specifying Input Variables

### Environment Variables


### Command-Line


### `terraform.tfvars` or `terraform.tfvars.json`


## Output Variables
* Equivalent to function return values
* Output of execution.


## Variable Data Types

Simple Types
* `string`
* `number`
* `bool`

Complex Types
* `list(TYPE)`
* `set(TYPE)`
* `map(TYPE)`
* `object`
* `tuple`


## References
* [Input Variables](https://developer.hashicorp.com/terraform/language/values/variables)
* [Data Types(https://developer.hashicorp.com/terraform/language/values/variables#type-constraints)