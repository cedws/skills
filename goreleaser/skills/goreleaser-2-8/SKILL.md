---
name: goreleaser-2-8
description: Apply GoReleaser 2.8 configuration, CLI, packaging, migration, and behaviour changes. Load for GoReleaser work targeting 2.8 or later when the model's knowledge may predate the 2025-03-13 release.
---

# GoReleaser 2.8

This overview applies to target GoReleaser versions of at least `2.8`.

- AUR and AUR Sources configurations accept custom install scripts and conditional `disable` fields; Ko configurations also accept `disable`.
- Git changelogs accept a custom `format`, correctly handle abbreviations and filters without a leading SHA, and can expose author details.
- Deprecated `archives.builds`, `nfpms.builds`, and `snaps.builds` are represented by `archives.ids`, `nfpms.ids`, and `snaps.ids` respectively.
- Pro-only NPM publishing generates packages that select and download the appropriate release archive.
- Pro-only native signing and notarisation covers DMGs and macOS application bundles.
- Pro-only templates gain `.IsMerging`, `.IsRelease`, and `reReplaceAll`; Cloudsmith publishing supports multiple distributions.
