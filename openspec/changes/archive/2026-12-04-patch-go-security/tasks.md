## 1. Patch default builds

- [x] 1.1 Align native, generation, CI, and release pins on Go 1.26.11; update the shared Docker and Compose builder image digest and current documentation.
- [x] 1.2 Update `golang.org/x/net` to v0.60.0 and refresh required module checksums.

## 2. Verify the fix

- [x] 2.1 Run unit, generation, and Compose builder configuration checks with the patched build settings.
- [x] 2.2 Verify Go and `x/net` versions in both Linux release executables.
- [x] 2.3 Rerun the Go advisory scan under Go 1.26.11 and record any remaining advisories and verification limits.
- [x] 2.4 Verify the pinned Go builder and run OCI smoke checks for both release architectures in CI. Direct inspection of the executables inside the images was not run; see `verification.md`.
