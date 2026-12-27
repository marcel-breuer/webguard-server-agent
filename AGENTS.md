# Repository Guidance

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository.

- Prefer the Dockerfile for builds and run `make check` before submitting changes.
- Keep the Linux targets to `amd64` and `arm64` unless release support is explicitly expanded.
- Preserve the outbound-only and least-privilege design; never add remote command execution or telemetry beyond the documented scope.
- Keep credentials, report URLs, local configuration, and customer data out of version control and logs.
- Keep pull requests focused, with tests and documentation updated when behaviour changes.

## CI/CD pipeline

- `.github/workflows/quality.yml`: runs `make test` on pull requests and pushes to `main`. There is no format, vet, or build job.
- `.github/workflows/release.yml`: on pushes to `main`, `create-tag` creates the next patch tag, then `release` runs `make check`, builds the artifacts, and writes `SHA256SUMS`.
- Dependabot and auto-merge are not configured.

Run every pipeline step locally before opening a pull request: `make test`, and for release changes also `make check`, `make dist VERSION=dev`, and `make deb VERSION=v0.0.0`.
