---
name: terragrunt-0-91
description: Apply Terragrunt 0.91 HCL, CLI, orchestration, migration, and behaviour changes. Load for Terragrunt work targeting 0.91 or later when the model's knowledge may predate the 2025-10-15 release.
---

# Terragrunt 0.91

This overview applies to target Terragrunt versions of at least 0.91.

## Dependency data

Breaking change: `dependency.<name>.inputs` is no longer exposed. Cross-unit data flows through `dependency.<name>.outputs`, backed by outputs from the delegated OpenTofu or Terraform configuration.

```hcl
dependency "network" {
  config_path = "../network"
}

inputs = {
  vpc_id = dependency.network.outputs.vpc_id
}
```
