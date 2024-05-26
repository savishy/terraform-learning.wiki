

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


### `terraform apply` 
- Apply configuration and achieve desired state


### `terraform destroy`

Destroy everything created in the plan
