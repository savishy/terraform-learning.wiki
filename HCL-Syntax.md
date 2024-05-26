## Variables

> The standard is to store variables in a `variables.tf` file.

### Input Variables
* Parameters for a Terraform module

```hcl
variable "filename" {
        default = "/home/rhyme/game.txt"
        type = string
}

resource "local_file" "games" {
        filename = var.filename
        sensitive_content = "fifa2021"
        file_permission = "0755"
}
~                                                                                  
~
```

### Specifying Input Variables

#### Environment Variables


#### Command-Line


#### `terraform.tfvars` or terraform.tfvars.json`


### Output Variables
* Output of execution


## Variable DataTypes