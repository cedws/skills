---
name: go
description: Write, review, refactor, and test modern Go while loading release-specific guidance newer than the model's knowledge cutoff. Use for any task involving Go source, modules, tooling, APIs, concurrency, tests, or Go code review.
---

# Go

## Load release supplements

Determine the Go version in use before making Go-specific decisions:

1. Find the `go.mod` governing the files in scope and read its `go` directive. Use that major version as the target, including when a newer `toolchain` directive is present.
2. If no applicable `go.mod` exists, run `go version` and extract the major version from output such as `go version go1.26.3 darwin/arm64`.
3. If neither source establishes a version, use an explicit version from the user's request. Otherwise ask for the target instead of assuming one.

Determine the model's knowledge cutoff. Compare the target Go version and the cutoff with the release table, then load every listed sibling skill whose version is at or below the target and whose release falls after the cutoff. Load selected skills oldest first.

| Go version | Release date | Skill |
| --- | --- | --- |
| 1.23 | 2024-08-13 | `go-1-23` |
| 1.24 | 2025-02-11 | `go-1-24` |
| 1.25 | 2025-08-12 | `go-1-25` |
| 1.26 | 2026-02-10 | `go-1-26` |

Resolve each skill as `../<skill>/SKILL.md` relative to this file. Read its complete instructions before continuing.
