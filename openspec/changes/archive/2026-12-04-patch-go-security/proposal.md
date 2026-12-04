## Why

The public console serves embedded files through Go's standard HTTP file server. The Go 1.26.5 release builders include the range-processing flaw described in [GO-2026-6609](https://pkg.go.dev/vuln/GO-2026-6609), so fixing API middleware or relying on ingress would not remove the vulnerable code from shipped binaries.

## What Changes

- Use Go 1.26.11 across native development, generation, CI, release binaries, and the digest-pinned Docker and Compose builders. This includes the console fix and the other Go standard-library fixes identified in the audit.
- Update `golang.org/x/net` to v0.60.0 to pick up the HTTP/2 fixes flagged in the audit, without assuming that the affected server paths are exposed in a DANS deployment.
- Verify the compiler and dependency versions in built artifacts and rerun the Go advisory scan. Existing installations must replace their binaries or images to receive the fix.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `cli-configuration-qa`: Require patched, aligned Go builds for release and development.

## Impact

Changes build tooling and dependencies, not console routing, authentication, API behavior, or database schema. No ingress change is required for the Go fix.
