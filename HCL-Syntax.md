## Variables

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

### Output Variables
* Output of execution