

https://developer.hashicorp.com/terraform/intro

## 3 Stages

```mermaid
graph TD;
    init-->plan;
    plan-->apply;
    apply-->destroy;
```

### `terraform init`

* Initialize a working directory
* Download provider 
* Create `terraform.lock.hcl`


#### About `terraform.lock.hcl`

* A lockfile, basically locks down the versions of providers. Similar to Python `requirements.txt` or equivalents.
* Recommend committing to version control.

### `terraform plan`

* Determines what actions are necessary to achieve desired state
* Not all the details are known in `plan` state. Things like content's `md5` hash will be known after apply.
* Some updates (e.g. file permission changes) may require Terraform to _replace_ the file. Terraform indicates this when you run `terraform plan`. 

```

  # local_file.games must be replaced
-/+ resource "local_file" "games" {
      ~ content_base64sha256 = "7op326P08JOGwoXqz+nfPzQyzQKq5gAzdKgMTq0a9Mc=" -> (known after apply)
      ~ file_permission      = "0777" -> "0755" # forces replacement
        # (3 unchanged attributes hidden)
    }

```

### `terraform apply` 
- Apply configuration and achieve desired state


### `terraform destroy`

Destroy everything created in the plan
