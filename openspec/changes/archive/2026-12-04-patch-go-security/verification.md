## Verified

- `make test`, `go vet ./...`, `make generate`, and `make generate-check` passed with Go 1.26.11 and `CGO_ENABLED=0`. Generation left the checked-in files unchanged. The default CGO generator link failed against the local macOS SDK.
- `make integration-contract` and `scripts/release_workflow_test.sh` passed. Compose selected the Dockerfile's pinned builder with both unset and empty overrides and honored an explicit override. The full development lifecycle contract timed out locally and later passed in PR CI.
- The release script built and verified both Linux executables. `go version -m` reported `go1.26.11` and `golang.org/x/net v0.60.0` in each. `scripts/release_test.sh` passed its reproducibility, size-budget, and tamper checks.
- `govulncheck -show verbose ./...` with Go 1.26.11 reported zero symbol-level or imported-package vulnerabilities. Two module-only advisories remain for the unused `golang.org/x/net/html` package: [GO-2026-6866](https://pkg.go.dev/vuln/GO-2026-6866) and [GO-2026-6860](https://pkg.go.dev/vuln/GO-2026-6860).
- All seven jobs in [PR CI](https://github.com/ncode/dans/actions/runs/47346418394) passed, including the development lifecycle, PostgreSQL 16 and 18 integration, and the TLS deployment rehearsal. The [unit job](https://github.com/ncode/dans/actions/runs/47346418394/job/145087197814) built both OCI images with the digest-pinned Go 1.26.11 builder and passed the smoke checks for `linux/amd64` and `linux/arm64`.

## Remaining

Registry access restrictions prevented a local OCI build. CI verified the OCI build inputs and runtime smoke checks, but did not inspect the Go and `x/net` metadata in the executables copied into the images. Direct metadata inspection was done only on the standalone release binaries. No artifacts were published or deployed.
