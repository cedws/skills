---
name: go-1-21
description: Apply Go 1.21 language features, tooling, standard-library APIs, migrations, and behaviour changes. Load for Go work targeting 1.21 or later when the model's knowledge may predate the 2023-08-08 release.
---

# Go 1.21

Apply this guidance only when the project's target Go version is at least 1.21.

## Language

- Use the built-in `min` and `max` functions instead of hand-written comparisons when selecting an extremum from a fixed set of ordered values.
- Use `clear` to empty a map or zero every element of a slice instead of writing deletion or zeroing loops.
- Rely on improved type inference for generic function arguments, assignment of generic functions, and interface method matching. Omit explicit type arguments when the compiler can infer them clearly.
- Do not use `panic(nil)` to represent a nil-valued panic. It now produces `*runtime.PanicNilError`, ensuring that a directly deferred `recover` returns a non-nil value. Use `GODEBUG=panicnil=1` only as temporary compatibility support.

## Toolchains and builds

- Treat the `go` directive in `go.mod` or `go.work` as a strict minimum version. Use the `toolchain` directive only to suggest a newer toolchain without raising the language and module-semantics minimum.
- Allow automatic toolchain selection when a module requires a newer Go release, subject to the project's download and reproducibility policy.
- Use the latest secure toolchain with an older `go` directive when compatibility with that language version is required; Go 1.21 selects version-sensitive `GODEBUG` defaults from the directive.
- Place a representative production CPU profile at `default.pgo` in a main package to enable profile-guided optimisation automatically. Use `-pgo` when the profile location or opt-out must be explicit.
- Use `go test -fullpath` when diagnostics must identify source files unambiguously. Use a directory with `go test -o` when compiling several test binaries.

## Generic collection and logging APIs

- Prefer the generic `slices` and `maps` packages over local implementations of common collection operations.
- Use `cmp.Compare`, `cmp.Less`, and `cmp.Ordered` when implementing ordered generic algorithms or supplying comparators to `slices` helpers.
- Use `log/slog` for structured, levelled logging. Pass stable keys and values or `slog.Attr` values rather than formatting data into an opaque message.
- Validate custom `slog.Handler` implementations with `testing/slogtest`.

## Standard library

- Use `context.WithoutCancel` only when work must deliberately outlive cancellation of its parent while retaining its values. Use `WithDeadlineCause`, `WithTimeoutCause`, and `Cause` when callers need the reason a deadline expired, and use `AfterFunc` for cancellation-triggered work.
- Return or wrap `errors.ErrUnsupported` for unsupported operations so callers can use `errors.Is` portably.
- Replace manual `sync.Once` wrappers that cache function results with `sync.OnceFunc`, `sync.OnceValue`, or `sync.OnceValues`.
- Replace deprecated `reflect.SliceHeader` and `reflect.StringHeader` conversions with `unsafe.Slice`, `unsafe.SliceData`, `unsafe.String`, or `unsafe.StringData`.
- Replace deprecated low-level `crypto/elliptic` curve operations with `crypto/ecdh` for ECDH. Use an appropriate maintained implementation for lower-level curve arithmetic.
- Use `runtime.Pinner` only when non-Go code must retain references to explicitly pinned Go memory; always unpin it when the foreign use ends.
- Use `testing.Testing` when runtime code must distinguish a `go test` binary without relying on command-line details.

## Experimental and compatibility features

- Enable the per-iteration loop-variable preview only for migration testing; the Go 1.21 language still uses one variable per loop by default.
- Build with `GOEXPERIMENT=cgocheck2` for the thorough cgo pointer checker. Do not use the removed runtime setting `GODEBUG=cgocheck=2`.
- Require macOS 10.15 or later and Windows 10 or Windows Server 2016 or later.
