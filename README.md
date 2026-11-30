# discovery.etcd.io (`discoveryserver`)

> [!WARNING]
> **Deprecated & Unmaintained:** The public `https://discovery.etcd.io` service and `etcd-io/discoveryserver` are **deprecated and unmaintained**.
>
> - Do **not** rely on `https://discovery.etcd.io` or `discoveryserver` for new deployments.
> - **`etcd` v3.7+ is incompatible** with `discoveryserver` — all v2 components including `v2discovery` and the `--discovery` flag were removed in `etcd` v3.7 ([etcd-io/etcd#20109](https://github.com/etcd-io/etcd/pull/20109)).
> - For `etcd` v3.6+, migrate to **native `v3discovery`** (`--discovery-endpoints` and `--discovery-token`), **static bootstrap** (`--initial-cluster`), or **DNS SRV discovery** (`--discovery-srv`).

This repository contains the server that historically powered the public etcd v2 discovery service at `https://discovery.etcd.io`. The legacy discovery protocol is documented in the [etcd v3.5 discovery protocol documentation](https://etcd.io/docs/v3.5/dev-internal/discovery_protocol/).

---

## `etcd` Version Compatibility

`discoveryserver` exposes the legacy etcd v2 discovery HTTP API (`/new` for token creation and v2-compatible token endpoints corresponding to the `/v2/keys/_etcd/registry/<token>` discovery protocol, served at `/<token>`, `/<token>/<machine>`, and `/<token>/_config/size`), backed internally by an etcd v3 cluster via `v2v3`.

| `etcd` Version | `v2discovery` (`--discovery`) Status | Compatibility with `discoveryserver` |
|---|---|---|
| **v3.7+** | **Removed** ([etcd#20109](https://github.com/etcd-io/etcd/pull/20109)) | **Incompatible** — `etcd` v3.7+ cannot use `discoveryserver` |
| **v3.6** | **Deprecated** in favor of native `v3discovery` | **Legacy / Migration only** — self-host only while migrating off `--discovery` |
| **v3.5 and earlier** | Supported (legacy) | **Legacy only** — plan migration before upgrading to v3.6+ / v3.7+ |

- **`etcd` v3.7+ (Incompatible):** All v2 components—including `v2discovery` and the `--discovery` flag—were completely removed in `etcd` v3.7 ([etcd-io/etcd#20109](https://github.com/etcd-io/etcd/pull/20109)). `etcd` v3.7+ clusters cannot bootstrap using `discoveryserver`.
- **`etcd` v3.6 (Deprecated):** `v2discovery` (`--discovery`) is deprecated in favor of native `v3discovery`. Self-hosting `discoveryserver` is only applicable to legacy `etcd` v3.5 / v3.6 clusters during migration.

---

## Recommended Alternatives & Migration

### 1. Native `v3discovery` (`etcd` v3.6+)

Starting in `etcd` v3.6, bootstrapping nodes can talk directly to a standard `etcd` v3 cluster over gRPC using `--discovery-endpoints` and `--discovery-token`. No `discoveryserver` proxy is required.

1. Generate a unique discovery token:
   ```bash
   TOKEN=$(uuidgen)
   ```

2. Initialize the expected cluster size in your helper `etcd` v3 cluster:
   ```bash
   etcdctl --endpoints=http://discovery-etcd.example.com:2379 \
     put /_etcd/registry/${TOKEN}/_config/size 3
   ```

3. Start each bootstrapping `etcd` member pointing directly at the helper cluster's gRPC endpoints:
   ```bash
   etcd --name etcd-node-1 \
     --listen-client-urls http://0.0.0.0:2379 \
     --advertise-client-urls http://192.168.1.10:2379 \
     --listen-peer-urls http://0.0.0.0:2380 \
     --initial-advertise-peer-urls http://192.168.1.10:2380 \
     --discovery-endpoints http://discovery-etcd.example.com:2379 \
     --discovery-token "${TOKEN}"
   ```

> [!NOTE]
> Both `--discovery-endpoints` and `--discovery-token` must be specified together. TLS and authentication for the discovery cluster can be configured with `--discovery-cacert`, `--discovery-cert`, `--discovery-key`, `--discovery-user`, and `--discovery-password`.

### 2. Static Bootstrap (`--initial-cluster`)

When member hostnames or IP addresses are known ahead of time, bootstrap directly with `--initial-cluster`:

```bash
etcd --name infra0 \
  --initial-advertise-peer-urls http://10.0.1.10:2380 \
  --listen-peer-urls http://10.0.1.10:2380 \
  --listen-client-urls http://10.0.1.10:2379,http://127.0.0.1:2379 \
  --advertise-client-urls http://10.0.1.10:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380 \
  --initial-cluster-state new
```

### 3. DNS SRV Discovery (`--discovery-srv`)

When DNS SRV records (`_etcd-server._tcp.<domain>` or `_etcd-server-ssl._tcp.<domain>`) are available, bootstrap using `--discovery-srv`:

```bash
etcd --name infra0 \
  --discovery-srv example.com \
  --initial-advertise-peer-urls http://10.0.1.10:2380 \
  --listen-peer-urls http://10.0.1.10:2380 \
  --listen-client-urls http://10.0.1.10:2379,http://127.0.0.1:2379 \
  --advertise-client-urls http://10.0.1.10:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster-state new
```

---

## Legacy Self-Hosting (`etcd` v3.5 / v3.6 Only)

> [!IMPORTANT]
> The instructions below apply **only** to legacy `etcd` v3.5 and v3.6 environments that still require `--discovery` during migration. `etcd` v3.7+ cannot use this server.

### Configuration

`discoveryserver` can be configured with either command-line flags or environment variables (prefixed with `DISC_`):

| Flag | Short | Environment Variable | Default | Description |
|---|---|---|---|---|
| `--addr` | `-a` | `DISC_ADDR` | `:8087` | Web service listen address (`host:port` or `:port`). |
| `--host` | `-h` | `DISC_HOST` | `https://discovery.etcd.io` | Discovery URL prefix prepended to tokens returned by `/new` (scheme + host only; no path, query, or fragment). |
| `--etcd` | `-e` | `DISC_ETCD` | `http://127.0.0.1:2379` | Backing `etcd` v3 endpoint URL (scheme + host only; no path, query, or fragment). |
| `--minage` | `-m` | `DISC_MINAGE` | `168h` | Minimum age of a discovery token before it is eligible for garbage collection. |
| `--gcfreq` | `-g` | `DISC_GCFREQ` | `5m` | Frequency of token garbage collection runs. |

### HTTP Endpoints

- `GET /new` (optional `?size=<N>`, default `3`): Generates a 32-character hex token and returns `<DISC_HOST>/<token>`.
- `GET` / `PUT` `/<token>`, `/<token>/`, `GET` / `PUT` / `DELETE` `/<token>/<machine>`, `GET` `/<token>/_config/size`: Legacy v2 discovery endpoints consumed by `etcd --discovery`.
- `GET /health`: Writes and deletes a probe token against the backing `etcd` cluster and returns `OK`.
- `GET /metrics`: Exposes Prometheus metrics.

### Building with Go Modules

Requires a [Go](https://go.dev/) toolchain matching the version specified in `go.mod`.

Build the binary:

```bash
go build -v -o ./bin/discovery .
```

Run against a local or remote backing `etcd` v3 endpoint:

```bash
./bin/discovery \
  --addr=:8087 \
  --host=https://discovery.example.com \
  --etcd=http://127.0.0.1:2379
```

Run tests:

```bash
go test -v -race ./...
```

(You can also run `./tests.sh` from the repository root.)

### Building with Docker

Build the container image:

```bash
docker build -t discoveryserver .
```

Run the container (exposes port `8087`):

```bash
docker run -p 8087:8087 \
  -e DISC_HOST=https://discovery.example.com \
  -e DISC_ETCD=http://127.0.0.1:2379 \
  discoveryserver
```

---

## Historical Notes

- **Architecture:** `discoveryserver` implemented a minimal etcd v2 discovery HTTP API on top of `etcd`'s `v2v3` adapter so the public `discovery.etcd.io` service could store state in an `etcd` v3 cluster instead of the legacy v2 storage engine.
- **Production Deployment (Archived):** See [etcd-io/discovery.etcd.io](https://github.com/etcd-io/discovery.etcd.io) for historical Kubernetes deployment manifests.
- **Google Cloud Build (Legacy):** `cloudbuild.dev.yaml` and `cloudbuild.prod.yaml` were used to build and deploy images via [Google Cloud Build](https://cloud.google.com/cloud-build/docs/):
  ```bash
  export ENV=dev # or prod
  gcloud builds submit . --config=cloudbuild.${ENV}.yaml --substitutions=COMMIT_SHA=$(git rev-parse HEAD)
  ```
