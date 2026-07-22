---
name: goreleaser-2-13
description: Apply GoReleaser 2.13 configuration, CLI, packaging, migration, and behaviour changes. Load for GoReleaser work targeting 2.13 or later when the model's knowledge may predate the 2025-11-30 release.
---

# GoReleaser 2.13

This overview applies to target GoReleaser versions of at least `2.13`.

- The `mcp` publisher registers MCP servers with the Model Context Protocol Registry, including repository metadata, OIDC authentication, packages, and transports.
- MCP Registry packages can point to OCI and NPM artifacts produced by the release.
- `dockers_v2` receives additional configuration and publishing refinements while remaining experimental.
- Cosign v3 migrations need configuration and command review because its signing behaviour differs from Cosign v2.
- Pro-only workflows include further package-publishing and release-automation capabilities identified in the version-matched schema.
