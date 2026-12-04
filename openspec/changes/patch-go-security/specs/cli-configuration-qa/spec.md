## ADDED Requirements

### Requirement: Builds include the audited Go security fixes

The default native release, CI, code generation, Docker, and Compose build paths SHALL use the same pinned, patched Go release. Released binaries and images SHALL incorporate the fixes for [GO-2026-6609](https://pkg.go.dev/vuln/GO-2026-6609) in the Go standard library and [GO-2026-6617](https://pkg.go.dev/vuln/GO-2026-6617) in Go and `golang.org/x/net`. The console SHALL remain available without authentication for its shell and public assets.

#### Scenario: Build a patched release

- **WHEN** release executables or OCI images are built with the repository defaults
- **THEN** their executable build metadata identifies the patched Go toolchain and a patched `golang.org/x/net` version
- **AND** the Docker and Compose defaults reference the same digest-pinned Go builder

#### Scenario: Access the public console

- **WHEN** an unauthenticated user opens the bundled console and fetches its assets
- **THEN** the console shell and assets load without any change to the API authentication boundary
