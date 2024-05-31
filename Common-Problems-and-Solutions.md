# Declare Resource Dependencies

[`depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)

* Most often Terraform infers dependencies automatically.
* To explicitly declare that something depends on another, use `depends_on`. 

# Invoke Executables Locally

[`local-exec`](https://developer.hashicorp.com/terraform/language/resources/provisioners/local-exec) provisioner.

```hcl
resource "aws_instance" "web" {
  # ...
  provisioner "local-exec" {
    command = "echo ${self.private_ip} >> private_ips.txt"
  }
}
```

> ❗ Provisioners are a last-resort; only when TF does not support it. [Read the doc.](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#provisioners-are-a-last-resort)


# Load Secrets

