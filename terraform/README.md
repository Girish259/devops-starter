### Terraform module

- `terraform init` will create `.terraform.lock.hcl` and download providers.
- By default this is safe to run without AWS creds using `-backend=false` for validation only.
- To apply against AWS later, export AWS creds or use a profile and remove `-backend=false`.
