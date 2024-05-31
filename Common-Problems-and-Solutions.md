## Declare Resource Dependencies

[`depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)

* Most often Terraform infers dependencies automatically.
* To explicitly declare that something depends on another, use `depends_on`. 

## Invoke Executables

Use the [`local-exec`](https://developer.hashicorp.com/terraform/language/resources/provisioners/local-exec) provisioner to run executable on local machine after the resource is provisioned.

```hcl
resource "aws_instance" "web" {
  # ...
  provisioner "local-exec" {
    command = "echo ${self.private_ip} >> private_ips.txt"
  }
}
```

To invoke executable on remote machine after provisioning, use [`remote-exec`](https://developer.hashicorp.com/terraform/language/resources/provisioners/remote-exec).

> ❗ Provisioners are a last-resort; only when TF does not support it. [Read the doc.](https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax#provisioners-are-a-last-resort)

## Load Secrets

