---
name: go-1-22
description: Apply Go 1.22 language features, tooling, standard-library APIs, migrations, and behaviour changes. Load for Go work targeting 1.22 or later when the model's knowledge may predate the 2024-02-06 release.
---

# Go 1.22

Apply this guidance only when the project's target Go version is at least 1.22.

## Language

- Rely on loop variables declared by a `for` loop being distinct for every iteration. Remove defensive shadow assignments added solely to prevent closures or goroutines from observing a later iteration's value.
- Range directly over an integer when iterating from zero to one less than a bound.

```go
for index := range count {
	process(index)
}
```

- Enable `GOEXPERIMENT=rangefunc` only to evaluate the preview of range-over-function iterators. Do not expose it as a stable language requirement in Go 1.22 libraries.

## Tools and workspaces

- Use `go work vendor` when a multi-module workspace needs a shared vendor directory. Do not treat that directory as both workspace and single-module vendoring state.
- Keep dependency changes inside modules; `go get` no longer works in legacy `GOPATH` mode.
- Expect `go test -cover` to report zero coverage for packages containing executable code but no tests.
- Run `go vet` to detect ineffective `append` calls, prematurely evaluated `time.Since` calls in `defer`, and malformed alternating key-value arguments to `log/slog`.
- Use the refreshed execution tracer for streamable traces, complete system-call durations, and correlation with operating-system clocks. Use `GOEXPERIMENT=noexectracer2` only to isolate a tracer regression.

## Randomness and versions

- Prefer `math/rand/v2` for new non-cryptographic random-number code. Use `IntN`, `UintN`, or generic `N` rather than the older `Intn`-style names, and choose `rand.New(rand.NewPCG(...))` or `rand.New(rand.NewChaCha8(...))` when local deterministic state is required.
- Use `crypto/rand.Read` for random bytes that protect secrets; do not replace it with `math/rand/v2`.
- Use `go/version` to validate and compare Go version strings instead of ad hoc lexical or numeric parsing.

## HTTP routing and filesystems

- Prefer `http.ServeMux` method and wildcard patterns for straightforward routing. Read wildcard values with `Request.PathValue`.

```go
mux.HandleFunc("GET /items/{id}", func(writer http.ResponseWriter, request *http.Request) {
	id := request.PathValue("id")
	serveItem(writer, request, id)
})
```

- Check existing patterns for braces, escaped paths, and conflicts before adopting the new routing semantics. Use `GODEBUG=httpmuxgo121=1` only as temporary migration support.
- Use `http.ServeFileFS`, `http.FileServerFS`, and `http.NewFileTransportFS` when content comes from an `fs.FS`.
- Use `archive/tar.Writer.AddFS` and `archive/zip.Writer.AddFS` instead of manually walking an `fs.FS` to populate an archive.

## Standard library and runtime

- Use `cmp.Or` to select the first non-zero value in an ordered fallback sequence.
- Use `slices.Concat` to concatenate multiple slices. Account for `Delete`, `DeleteFunc`, `Compact`, `CompactFunc`, and `Replace` now zeroing obsolete elements, which avoids retaining references beyond the new length.
- Replace `reflect.TypeOf((*T)(nil)).Elem()` with `reflect.TypeFor[T]()` and replace deprecated `reflect.PtrTo` with `reflect.PointerTo`.
- Replace the deprecated `/gc/pauses:seconds` runtime metric with `/sched/pauses/total/gc:seconds`; use the new stopping and total pause histograms when distinguishing stop coordination from the complete pause.
- Prepare `go/types` consumers for alias nodes by testing with `GODEBUG=gotypesalias=1`. Handle aliases explicitly rather than assuming every named-looking type is a `*types.Named`.

## Security and compatibility

- Expect TLS servers with no explicit minimum to require TLS 1.2 and pre-TLS 1.3 defaults to exclude non-ECDHE cipher suites. Configure explicit legacy policy only when interoperability requires it; use `tls10server=1` or `tlsrsakex=1` only as temporary migration support.
- Use `CertPool.AddCertWithConstraint` when a custom trust root requires additional chain-building checks.
- Expect `slices.Insert` to panic for every out-of-range insertion index, including when no values are inserted.
