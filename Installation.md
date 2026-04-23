# Installation

## Docker (recommended)

The simplest way to run YipYap is with Docker Compose:

```bash
curl -O https://raw.githubusercontent.com/YipYap-run/YipYap-FOSS/main/docker-compose.yml
docker compose up -d
```

YipYap will be available at `http://localhost:8080`.

## Docker standalone

```bash
docker run -d \
  --name yipyap \
  -p 8080:8080 \
  -v yipyap-data:/data \
  -e YIPYAP_DB_DSN=/data/yipyap.db \
  -e YIPYAP_JWT_SECRET=change-me-to-a-random-string \
  ghcr.io/yipyap-run/yipyap-foss:latest
```

## Binary releases

Download pre-built binaries from [GitHub Releases](https://github.com/YipYap-run/YipYap-FOSS/releases). Archives are available for Linux (amd64, arm64) and macOS (amd64, arm64).

```bash
tar xzf yipyap-foss_linux_amd64.tar.gz
./yipyap
```

## From source

Prerequisites:
- Go 1.24 or later
- Node.js 20+ and npm (for building the frontend)

```bash
git clone https://github.com/YipYap-run/YipYap-FOSS.git
cd YipYap-FOSS

# Build frontend
cd frontend && npm ci && npm run build && cd ..

# Build backend (embeds frontend assets)
go build -o yipyap ./cmd/yipyap

# Run
./yipyap
```

See [[Configuration]] for environment variables, or [[Docker Compose|Docker-Compose]] for a full Compose reference.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
