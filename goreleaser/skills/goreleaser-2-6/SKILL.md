---
name: goreleaser-2-6
description: Apply GoReleaser 2.6 configuration, CLI, packaging, migration, and behaviour changes. Load for GoReleaser work targeting 2.6 or later when the model's knowledge may predate the 2025-01-22 release.
---

# GoReleaser 2.6

This overview applies to target GoReleaser versions of at least `2.6`.

- Bun and Deno builders extend multi-language release builds, and `goreleaser init` detects their projects.
- Archive entries accept multiple `formats`; each `format_overrides` entry can likewise select multiple formats.
- Announcer `enabled` fields accept templates for release-dependent announcements.
- Native macOS signing accepts an entitlements file, and MSI builders accept WiX extensions.
- Pro-only changelog AI integrations can use ChatGPT, Anthropic, or Ollama with a configurable prompt.
- Pro-only app bundles accept extra and templated extra files, including a replacement `Info.plist`.
