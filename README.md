# WebGuard Server Agent

[![Release](https://img.shields.io/github/v/release/marcel-breuer/webguard-server-agent)](https://github.com/marcel-breuer/webguard-server-agent/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small Linux agent that sends CPU, memory, load, and uptime data to [WebGuard](https://github.com/marcel-breuer/webguard). It can also report the result of local HTTP and TCP checks for services that are not reachable from outside.

The agent only makes outbound requests. It opens no port, accepts no remote commands, and does not collect filesystem, process, environment, mount, or cloud metadata.

## Requirements

- Linux with systemd on `amd64` or `arm64`
- A Server Health monitoring in WebGuard, which provides the private report URL

## Installation

### Debian and Ubuntu

Download the `.deb` package and `SHA256SUMS` from the [latest release](https://github.com/marcel-breuer/webguard-server-agent/releases/latest), verify the checksum, and install the package:

```sh
sha256sum --check --ignore-missing SHA256SUMS
sudo apt install ./webguard-server-agent_VERSION_ARCH.deb
sudoedit /etc/webguard-server-agent/config.json
sudo systemctl restart webguard-server-agent
```

The package creates a dedicated system user and enables the systemd service. Upgrades keep the configuration and queued reports.

### Other distributions

Clone this repository, download the binary for your architecture from the latest release, and verify its checksum. Then run the installer from the repository root:

```sh
chmod +x ./webguard-server-agent_VERSION_linux_ARCH
sudo ./scripts/install.sh ./webguard-server-agent_VERSION_linux_ARCH
sudoedit /etc/webguard-server-agent/config.json
sudo systemctl enable --now webguard-server-agent
```

## Configuration

Start from [`config.example.json`](config.example.json). Copy the report URL from the monitoring's detail page in WebGuard.

> [!IMPORTANT]
> The report URL is the agent's only credential. Do not share it.

The agent reports every 60 seconds by default; the minimum sampling interval is 10 seconds. You can add up to 20 local service checks. Their targets must be `localhost` or a loopback address, and targets, headers, and credentials never leave the server.

## Operation

```sh
sudo webguard-server-agent --status            # local queue state, no network access
sudo webguard-server-agent --once              # collect and send one report
sudo journalctl -u webguard-server-agent -f    # follow the logs
```

**Upgrade a manual installation:** stop the service, replace `/usr/bin/webguard-server-agent` with a verified binary, and start the service again. To roll back, repeat this with the previous binary.

**Uninstall:** `sudo apt-get remove webguard-server-agent` keeps the configuration and queued reports; `purge` deletes them. For a manual installation, disable the service and remove the binary and unit file. Delete `/etc/webguard-server-agent` and `/var/lib/webguard-server-agent` only if you no longer need the configuration and queue.

## Reliability and security

- **Retries:** connection failures, timeouts, HTTP `429`, and `5xx` responses are retried up to 10 times with exponential backoff and jitter, at most five minutes apart. Authentication, validation, redirect, and oversized-response failures are not retried.
- **Offline queue:** unsent reports are stored on disk up to the configured age, 64 MiB, or 4,096 reports. The oldest reports are removed first.
- **Limits:** reports and response bodies are capped at 64 KiB, and each request at 15 seconds.
- **TLS:** the agent verifies the server with the system certificates. You can add a custom CA file, which requires TLS 1.2 or newer. Redirects are not followed.
- **Logs:** the report URL is redacted.
- **Collection:** the agent reads only `/proc/stat`, `/proc/loadavg`, `/proc/meminfo`, and `/proc/uptime`.
- **Service checks:** each check times out after at most 30 seconds. HTTP checks do not follow redirects or read response bodies.
- **systemd:** the service runs as an unprivileged user with a hardened unit that can write only to its state directory.

Reports follow the [server agent API contract](https://github.com/marcel-breuer/webguard/blob/main/docs/integrations/server-agent-api.md) with `schema_version: 1`; see the [example report](testdata/core-v1-report.json). New optional fields are compatible. Renaming a field or changing its meaning requires a new schema version and a matching WebGuard release. Retried reports keep their original sample time and report ID.

## Development

Use Go 1.24 or the included Dockerfile.

```sh
make check              # full quality suite
make dist VERSION=dev   # release binaries
make bench              # benchmarks with 1 CPU and 128 MiB memory
```

Run the benchmarks on hardware similar to your target before changing sampling, retry, or queue defaults.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), and open an issue before starting a larger change.

## License

[MIT](LICENSE)
