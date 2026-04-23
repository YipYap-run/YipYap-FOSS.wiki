# Installation

## Docker (recommended)

The simplest way to run YipYap is with Docker Compose:

```bash
curl -O https://raw.githubusercontent.com/YipYap-run/YipYap-FOSS/main/docker-compose.yml
docker compose up -d
```

YipYap will be available at `http://localhost:8080`.

See [[Docker Compose|Docker-Compose]] for a fully annotated reference including SMTP, reverse proxy, and volume-mount examples.

## Docker (standalone)

```bash
docker run -d \
  --name yipyap \
  -p 8080:8080 \
  -v yipyap-data:/data \
  -e YIPYAP_DB_DSN=/data/yipyap.db \
  -e YIPYAP_JWT_SECRET="$(openssl rand -base64 32)" \
  -e YIPYAP_NOTIFICATION_KEY="$(openssl rand -hex 16)" \
  ghcr.io/yipyap-run/yipyap-foss:latest
```

## Binary releases

Pre-built binaries are published on [GitHub Releases](https://github.com/YipYap-run/YipYap-FOSS/releases). Archives follow the naming pattern `YipYap-FOSS-<version>-<os>-<arch>.tar.gz`. Available platforms:

| OS | Architectures |
|---|---|
| Linux | `amd64`, `arm64`, `armv6`, `armv7` |
| macOS | `amd64`, `arm64` |

```bash
curl -LO https://github.com/YipYap-run/YipYap-FOSS/releases/latest/download/YipYap-FOSS-1.0.0-linux-amd64.tar.gz
tar xzf YipYap-FOSS-1.0.0-linux-amd64.tar.gz
./yipyap
```

A `checksums.txt` file is published alongside the archives for integrity verification.

## From source

Prerequisites:

- Go 1.24 or later
- Node.js 20+ and npm (for building the embedded frontend)

```bash
git clone https://github.com/YipYap-run/YipYap-FOSS.git
cd YipYap-FOSS

# Build frontend assets (embedded into the binary via go:embed).
cd web && npm ci && npm run build && cd ..

# Build the Go binary.
go build -o yipyap ./cmd/yipyap

# Run it.
./yipyap
```

See [[Configuration]] for environment variables, or [[Docker Compose|Docker-Compose]] for a full Compose reference.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
