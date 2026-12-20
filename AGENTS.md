# Repository Guidance

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository.

- Prefer the Dockerfile for builds and run `make check` before submitting changes.
- Keep the Linux targets to `amd64` and `arm64` unless release support is explicitly expanded.
- Preserve the outbound-only and least-privilege design; never add remote command execution or telemetry beyond the documented scope.
- Keep credentials, report URLs, local configuration, and customer data out of version control and logs.
- Keep pull requests focused, with tests and documentation updated when behaviour changes.

## CI/CD-Pipeline

- `.github/workflows/quality.yml`: `make test` bei Pull Requests und Pushes auf `main`. Kein Format-/Vet-/Build-Job, keine Browser-/E2E-Tests.
- `.github/workflows/release.yml`: bei Pushes auf `main` nächster Patch-Tag (`create-tag`), dann `release` (`make check`, Builds, `SHA256SUMS`).
- Kein Dependabot, kein Auto-Merge-Workflow.

Regel: Vor jedem PR lokal alle Pipeline-Schritte ausführen (`make test`, für Releases zusätzlich `make check`, `make dist VERSION=dev`, `make deb VERSION=v0.0.0`).
