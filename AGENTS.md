# AGENTS.md

## Cursor Cloud specific instructions

### Project layout

- **UMH Core** (`umh-core/`): primary Go application — single-container edge gateway. All development commands run from this directory.
- **UMH Classic** (`deployment/`): legacy Helm chart deployment — not needed for core development.

### Prerequisites

| Dependency | Version | Notes |
|---|---|---|
| Go | 1.26.1 | Must match `umh-core/go.mod`. Install via `go.dev/dl/`. |
| Docker | 28.x | Required for `make build` and all `make test-*` targets. |
| Go dev tools | see Makefile | `cd umh-core && make install` installs golangci-lint, ginkgo, nilaway, lefthook, betteralign, gotestsum. |

### Common commands (run from `umh-core/`)

See `CLAUDE.md` and `umh-core/Makefile` for the full list. Key commands:

- **Vet**: `make vet`
- **Lint**: `make lint` (golangci-lint, 0 issues expected on `staging`)
- **Unit tests**: `make unit-test` (~7 min, no Docker needed)
- **Build**: `make build` (Docker image, ~2 min)
- **Run (GraphQL demo)**: `make test-graphql` (starts container with GraphQL playground on port 8090)
- **Integration tests**: `make integration-test` (requires Docker, 4 GB+ RAM, 2 CPUs)

### Cloud VM caveats

- **Docker cgroup workaround**: The Cloud VM runs inside a Firecracker VM. Docker containers need `--cgroupns host` instead of `--memory`/`--cpus` flags. The `make test-*` targets pass `--memory 4096m --cpus 2` which may fail with a cgroup error; run the container directly with `--cgroupns host` and without resource limits instead.
- **Docker storage driver**: Requires `fuse-overlayfs` and `iptables-legacy` (configured in `/etc/docker/daemon.json`).
- **PATH**: Ensure `/usr/local/go/bin` and `$HOME/go/bin` are on `PATH` for Go and dev tools.
- **Go dependencies are vendored**: `umh-core/vendor/` is committed; no network fetch needed for `go build`/`go test`.
