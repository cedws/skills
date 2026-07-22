---
name: goreleaser-2-7
description: Apply GoReleaser 2.7 configuration, CLI, packaging, migration, and behaviour changes. Load for GoReleaser work targeting 2.7 or later when the model's knowledge may predate the 2025-02-11 release.
---

# GoReleaser 2.7

This overview applies to target GoReleaser versions of at least `2.7`.

- OSS binaries can read Pro configurations during snapshot builds.
- Artifactory configurations accept `skip`.
- Pro release tags no longer carry a `-pro` suffix; current GoReleaser GitHub Actions resolve the new tag form.
- Pro-only MSI generation supports ARM64 and WiX 4 or later.
- Pro-only package repositories support Fury APK packages and Cloudsmith components and channels; DockerHub descriptions can derive from global metadata.
- Pro-only hooks accept `if` expressions for conditional execution.
