---
name: goreleaser-2-11
description: Apply GoReleaser 2.11 configuration, CLI, packaging, migration, and behaviour changes. Load for GoReleaser work targeting 2.11 or later when the model's knowledge may predate the 2025-07-09 release.
---

# GoReleaser 2.11

This overview applies to target GoReleaser versions of at least `2.11`.

- Homebrew Cask `custom_block` content is emitted near the beginning of the Cask.
- The singular Cask field `manpage` is renamed to `manpages` to match the Homebrew Cask API.
- Git-repository publishers can configure commit signing.
- Pro-only Cloudsmith publishing accepts `republish`.
- Pro-only custom publishers can name captured command output with `output`, making it available to later templates through `.Outputs`.
- Pro-only nightly releases can be created before a repository has any tags.
