# AGENTS.md

Production-ready self-hosted Terraform Registry for air-gapped and private environments.

## Scope guardrails — read before making changes

This registry is intentionally small, lightweight, and portable. Before adding a feature, check this list:

**In scope:** Terraform protocol serving, filesystem storage, `tfreg` CLI (push/pull/bundle/import/list/delete), OCI import/export for ECR promotion pipelines, RBAC API keys, OIDC (Keycloak / e-ICAM), metrics, audit logs, air-gapped operability.

**Out of scope — handled by Advana/WDP:** Runtime artifact scanning (Trivy/Checkov), quarantine/waiver policies, security dashboards, promotion channel enforcement.

**Out of scope — removed:** Webhooks (no use case in target deployment).

**Never add:** Mandatory external service calls, telemetry, auto-update checks, Docker socket exposure, database dependencies.

If a research task or issue proposes something in the out-of-scope list, close it with a reference to Advana/WDP or note it as not applicable. Do not re-introduce removed subsystems.

## Architecture

Filesystem-only storage (PVC-mountable), zero cloud dependencies. Single Go binary + CLI tool.

```
registry-server/          # Server (Go, gorilla/mux)
  main.go                 # Router, protocol handlers, graceful shutdown
  storage.go              # Filesystem storage with atomic writes
  api.go                  # Management API (CRUD, deprecation, GC)
  auth.go                 # RBAC with per-user API keys (JSON file)
  middleware.go            # Rate limiter, audit log, upload validation
  metrics.go              # Prometheus + JSON metrics
  crypto.go               # SHA256, GPG verification helpers
  ui.go                   # Embedded web UI (go:embed)
  ui/                     # Dashboard HTML/CSS/JS

cmd/tfreg/                # CLI tool (Go, zero deps)
  main.go                 # push/pull/bundle/import/list/delete
  archive.go              # zip/tar.gz helpers

Dockerfile                # Multi-stage: server + CLI
docker-compose.yml        # Quick start
```

## Build & Run

```bash
# Server
cd registry-server && go build -o terraform-registry .

# CLI
cd cmd/tfreg && go build -o tfreg .

# Run
STORAGE_PATH=./data BASE_URL=http://localhost:8080 PORT=8080 ./terraform-registry

# Tests
cd registry-server && go test -v ./...

# Docker
docker-compose up -d
```

## Toolchain & CI (verified 2026-10-15, re-checked 2026-11-01)

- **Go 1.27.2 is the pinned language version** in `registry-server/go.mod`, `cmd/tfreg/go.mod`, and both CI workflows (`go-version: '1.27.2'`). The bump was security-driven (GO-2026-6617, an HTTP/2 HPACK race; the 1.27.1 step fixed stdlib `govulncheck` findings) — don't lower it to work around tooling friction.
- **The build image is allowed to run ahead of the language pin** (as of 2026-11-01): `Dockerfile` uses `golang:1.27.3-alpine` after dependabot PR #48, while `go.mod` and the workflows stay on 1.27.2. That pin is still >= the `go` directive, so it is fine — but if you touch the toolchain, bump the image, `go.mod`, and both workflows together rather than inventing a fourth version.
- **Local checkout is a mirror, not the source of truth**: on 2026-11-01 `origin/main` carried 8 unreviewed dependabot merges (#46 login-action 4.7.0, #47 trivy-action, #48 golang 1.27.3, #49 `oras.land/oras-go/v2` 2.6.2→2.6.4 in `cmd/tfreg`) that the on-disk tree had not fast-forwarded to; everything above was then read from `origin/main`, and the checkout was fast-forwarded on 2026-11-02 (doc-commit conflict resolved by rebase). Check `git status -sb` for `behind` before reading a version out of the working tree, and never `git checkout` over the drift to make docs match — dependabot merges land on `origin/main` and the working tree follows later.
- **`govulncheck` v1.6.0 is a blocking CI gate** for both modules. A new finding fails the build.
- **`gosec` v2.29.0 is advisory only** (`|| true` in `.github/workflows/ci.yml` and `release.yml`) because gosec's SSA analysis lags new Go releases and errored on 1.27.x export data. Fix real findings, but don't read the job status as a gate.
- **Releases publish the registry image only** — the scanner image was removed from `release.yml` along with the scanning subsystem (see Scope guardrails); don't re-add it.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `STORAGE_PATH` | `/var/lib/terraform-registry` | Filesystem storage root (mount PVC here) |
| `BASE_URL` | `http://localhost:8080` | Public URL for download links |
| `PORT` | `8080` | Listen port |
| `API_KEYS_FILE` | `{STORAGE_PATH}/keys.json` | API key file (auto-generated on first run) |
| `REGISTRY_API_KEY` | (empty) | Legacy single-key auth (deprecated, use keys.json) |
| `AUDIT_LOG` | (empty) | Path to audit log file |
| `RATE_LIMIT` | `100` | Requests per window |
| `RATE_WINDOW` | `1m` | Rate limit window duration |
| `MAX_UPLOAD_MB` | `500` | Maximum upload size in MB |
| `LOG_LEVEL` | `info` | `info` or `debug` |

## API Keys (RBAC)

First run auto-generates `keys.json` with a default admin key printed to stderr.
Permissions: `read` (GET), `write` (POST/uploads), `admin` (DELETE, config).
Terraform protocol endpoints are always public (no auth needed for `terraform init`).

## Storage Layout

```
{STORAGE_PATH}/
├── providers/{ns}/{name}/
│   ├── index.json                    # Version list
│   └── {version}/
│       ├── {os}_{arch}.json          # Platform metadata + shasum
│       ├── metadata.json             # Version metadata, deprecation, GPG key
│       └── terraform-provider-{name}_{version}_{os}_{arch}.zip
├── modules/{ns}/{name}/{provider}/
│   ├── index.json
│   └── {version}/
│       ├── module.tar.gz
│       └── metadata.json
├── keys.json                         # API keys
└── tmp/                              # Temp uploads (GC'd hourly)
```

## Endpoints

### Terraform Protocol (always public)
- `/.well-known/terraform.json` — Discovery
- `/v1/providers/{ns}/{type}/versions` — Provider versions
- `/v1/providers/{ns}/{type}/{ver}/download/{os}/{arch}` — Download metadata
- `/{hostname}/{ns}/{type}/index.json` — Network mirror
- `/v1/modules/{ns}/{name}/{provider}/versions` — Module versions
- `/v1/modules/{ns}/{name}/{provider}/{ver}/download` — Module download (204 + X-Terraform-Get)

### Management API (auth required for mutations)
- `GET /api/v1/stats` — Registry statistics
- `GET /api/v1/providers` — List providers
- `POST /api/v1/providers/{ns}/{name}/{ver}/{os}/{arch}` — Upload provider
- `DELETE /api/v1/providers/{ns}/{name}/{ver}` — Delete version (admin)
- `POST /api/v1/providers/{ns}/{name}/{ver}/deprecate` — Deprecate version
- `GET /api/v1/modules` — List modules
- `POST /api/v1/modules/{ns}/{name}/{provider}/{ver}` — Upload module
- `DELETE /api/v1/modules/{ns}/{name}/{provider}/{ver}` — Delete (admin)
- `POST /api/v1/modules/{ns}/{name}/{provider}/{ver}/deprecate` — Deprecate
- `POST /api/v1/gc` — Trigger garbage collection (admin)

### Operations
- `GET /health` — Health check (JSON)
- `GET /metrics` — Prometheus/JSON metrics
- `GET /ui` — Web dashboard

## Production Deployment

Mount PVC at `STORAGE_PATH`. All writes are atomic (temp+rename).
File-level mutex prevents concurrent writes to same artifact.
Hourly GC cleans orphaned temp files. Graceful shutdown on SIGTERM/SIGINT.

Run exactly one registry process per filesystem volume. Persist the complete storage volume. TLS is supplied by a reverse proxy or ingress.

```yaml
# Kubernetes PVC
volumes:
  - name: registry-data
    persistentVolumeClaim:
      claimName: terraform-registry-data
volumeMounts:
  - mountPath: /var/lib/terraform-registry
    name: registry-data
```

## Local docker smoke stack (observed 2026-12-05)

A compose stack runs on SIDEPIECE as project `tfreg-smoke` (container
`tfreg-smoke-terraform-registry-1`, service `terraform-registry`, `127.0.0.1:5502` → 8080,
created 2026-09-25, last (re)started 2026-12-02T06:52Z, restart count 0). Its compose labels point at
this repo's `docker-compose.yml`, but it does **not** match anything in it:

- It runs the **scanner** image, and that image *is* present locally as
  `ghcr.io/brandencobb/terraform-registry-scanner:v2.3.1` (ID `3a05789a…`, exactly the image the
  container is running — re-verified 2026-12-05 21:00; a doc pass earlier that day recorded the ID as
  missing from the store, which is no longer true). A plain `restart` is therefore safe, but a
  `docker compose -p tfreg-smoke up` **recreate** still switches image: the compose file's `image:`
  resolves to the non-scanner `ghcr.io/brandencobb/terraform-registry:v2.3.1`, which is not local
  (only `…:2.4.0` is), so the recreate pulls the 36 MB non-scanner build and loses
  `SCAN_MAX_REPORT_MB` / `TRIVY_CACHE_DIR` scanner behaviour.
- `BASE_URL=http://127.0.0.1:5502` and a throwaway `REGISTRY_API_KEY` (`compose-smoke-key`) were passed
  as ad-hoc env; neither is declared in the compose file, so a recreate drops the key and moves the
  port back to `${REGISTRY_PORT:-5000}` (current mapping `127.0.0.1:5502` → `8080`).
- The compose file pins `v2.3.1` in both `image:` and `build.args.VERSION` while the repo is tagged
  `v2.4.0` — anything exercised on :5502 is v2.3.1-scanner behaviour, not `main`'s. Bump both pins
  (or override `IMAGE_TAG`) and rebuild before trusting a smoke run.

Treat :5502 as a stale ad-hoc environment, not a deployment of the current tree. Nothing in
`scripts/`, `tests/` or the Makefile references it; tear it down with
`docker compose -p tfreg-smoke down` when it is no longer useful.

## CLI (tfreg)

```bash
export TFREG_REGISTRY=https://registry.internal.example.com
tfreg push provider --namespace hashicorp --name aws --version 6.31.0 --file provider.zip
tfreg push module --namespace example --name vpc --provider aws --version 1.0.0 --file module.tar.gz
tfreg list providers
tfreg pull provider --namespace hashicorp --name aws --version 6.31.0
tfreg bundle provider --namespace hashicorp --name aws --version 6.31.0 --binary ./terraform-provider-aws
tfreg import --oci-ref "$ECR/terraform/providers/acme/example:1.2.3-linux-amd64" --oci-username AWS --oci-password-stdin
tfreg delete provider --namespace hashicorp --name aws --version 6.31.0
```

## Air-Gapped Deployment

The registry has no mandatory external service calls. For air-gapped environments:
1. Build the container image in an internet-connected environment
2. Transfer the image and any provider/module ZIPs via approved media
3. `docker load` the image, start the registry, and use `tfreg push` or `tfreg import` to populate artifacts
4. Configure Terraform clients to use the internal registry as a network mirror (see README)
