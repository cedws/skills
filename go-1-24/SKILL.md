---
name: go-1-24
description: Apply Go 1.24 language features, tooling, standard-library APIs, migrations, and behaviour changes. Load for Go work targeting 1.24 or later when the model's knowledge may predate the 2025-02-11 release.
---

# Go 1.24

Apply this guidance only when the project's target Go version is at least 1.24.

## Language

- Use parameterised type aliases when an existing generic type must be re-exported or renamed without creating a distinct defined type.
- Do not depend on `GOEXPERIMENT=noaliastypeparams`; it is a temporary opt-out and the corresponding experiment switch is removed in Go 1.25.

## Tools and modules

- Track executable dependencies with `tool` directives in `go.mod` instead of blank imports in `tools.go`. Add one with `go get -tool`, run it with `go tool`, and use the `tool` meta-pattern to upgrade or install all tracked tools.
- Use `go build -json`, `go install -json`, and `go test -json` when automation needs structured build diagnostics. Update consumers to distinguish build actions interleaved with test actions.
- Configure `GOAUTH` for authenticated private-module fetches instead of embedding credentials in repository configuration.
- Use `GODEBUG=toolchaintrace=1` when diagnosing automatic toolchain selection.
- Run `go vet` to catch malformed tests, non-constant `fmt.Printf(s)` calls without arguments, invalid point-release build tags, and copied locks in three-clause loop variables.
- Apply `#cgo noescape` and `#cgo nocallback` only when the C function's behaviour proves the annotation; incorrect declarations can invalidate compiler assumptions.

## Runtime and resource lifetime

- Prefer `runtime.AddCleanup` to `runtime.SetFinalizer`. Use it for one or more cleanups without delaying reclamation or creating the same cycle-related leaks as finalisers.
- Use `weak.Pointer` only for low-level caches, weak maps, or canonicalisation structures that cannot use `unique`; do not use weak reachability as ordinary ownership.
- Treat the Swiss-table map and new runtime mutex as defaults. Use `GOEXPERIMENT=noswissmap` or `nospinbitmutex` only to isolate an upgrade regression.

## Filesystems and encoding

- Use `os.OpenRoot` and `os.Root` operations when filesystem access must remain beneath a directory, including across symbolic links.
- Prefer iterator-returning `bytes` and `strings` split, field, and line functions when streaming values avoids an intermediate slice.
- Implement `encoding.TextAppender` or `encoding.BinaryAppender` when a type can append its representation into caller-owned storage and avoid a fresh allocation.
- Use the JSON `omitzero` tag when the semantic requirement is to omit a zero value, especially zero `time.Time` values. Keep `omitempty` for JSON-empty semantics.
- Use iterator methods in `go/types` rather than `Len` and `At` index loops when traversing exposed sequences.

## Cryptography

- Use the standard-library `crypto/mlkem`, `crypto/hkdf`, `crypto/pbkdf2`, and `crypto/sha3` packages instead of their `golang.org/x/crypto` predecessors when Go 1.24 is the minimum target.
- Use `cipher.NewGCMWithRandomNonce` when AES-GCM nonce generation and ciphertext prefixing should be handled by the AEAD. Do not separately supply a nonce to that AEAD.
- Replace deprecated OFB and CFB modes with authenticated AEAD modes. Use CTR only when an unauthenticated stream mode is explicitly required.
- Reject RSA keys smaller than 1024 bits. Use `GODEBUG=rsa1024min=0` only in a test that must exercise a legacy key.
- Use `crypto/rand.Text` for cryptographically secure random text.
- Use `crypto/subtle.WithDataIndependentTiming` around code that requires supported architecture-specific data-independent timing.
- Expect X25519MLKEM768 to be enabled in TLS defaults and the earlier experimental X25519Kyber768Draft00 mechanism to be unavailable.
- Select a Go Cryptographic Module with `GOFIPS140` and enable FIPS mode with `GODEBUG=fips140=...` only when the deployment's compliance policy requires it.

## Testing

- Prefer `for b.Loop() { ... }` in benchmarks so setup runs once and benchmarked calls remain live against compiler elimination.
- Use `T.Context` or `B.Context` for work that must be cancelled after the test finishes and before cleanup functions run.
- Use `T.Chdir` or `B.Chdir` for a scoped working-directory change in tests.
- Enable `GOEXPERIMENT=synctest` only to evaluate deterministic concurrent tests with virtual time and quiescence detection. Treat the Go 1.24 API as unstable.

## Compatibility

- Replace calls to deprecated `runtime.GOROOT` with locating the `go` executable and invoking `go env GOROOT` when the installation root is needed.
- Do not call deprecated `math/rand.Seed`; create and seed a local generator when reproducibility is required.
- Configure HTTP versions through `http.Server.Protocols`, `http.Transport.Protocols`, and their HTTP/2 settings. Enable unencrypted HTTP/2 only when prior-knowledge h2c is intended.
- Require Linux kernel 3.2 or later. Treat macOS 11 as the final supported macOS baseline for this release and remove the broken `windows/arm` target.
- Use `//go:wasmexport` and `-buildmode=c-shared` only for supported WebAssembly host exports or WASI reactor/library builds.
