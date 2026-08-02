---
name: terragrunt-0-90
description: Apply Terragrunt 0.90 HCL, CLI, orchestration, migration, and behaviour changes. Load for Terragrunt work targeting 0.90 or later when the model's knowledge may predate the 2025-10-10 release.
---

# Terragrunt 0.90

This overview applies to target Terragrunt versions of at least 0.90.

## Removed commands

Breaking change: the final deprecated CLI redesign commands were removed. Supported replacements are:

| Removed | Replacement |
| --- | --- |
| `terragrunt-info` | `info print` |
| `hclfmt` | `hcl fmt` |
| `hclvalidate` | `hcl validate` |
| `validate-inputs` | `hcl validate --inputs` |
| `render-json` | `render --json -w` |
| `graph-dependencies` | `dag graph` |
| `output-module-groups` | `find --dag --json` |
