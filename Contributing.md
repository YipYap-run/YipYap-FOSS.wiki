# Contributing

Thank you for your interest in contributing to YipYap FOSS. This guide covers the development workflow.

## Development setup

Prerequisites:

- Go 1.24 or later
- Node.js 20+ and npm
- Git
- `golangci-lint` (for linting)

```bash
git clone https://github.com/YipYap-run/YipYap-FOSS.git
cd YipYap-FOSS
```

## Building from source

```bash
# Install frontend dependencies and build the embedded UI.
cd web
npm ci
npm run build
cd ..

# Build the Go binary (embeds web/dist via go:embed).
go build -o yipyap ./cmd/yipyap
```

## Running in development

For hot-reloading during frontend work:

```bash
# Terminal 1: frontend dev server (proxies API calls to :8080).
cd web && npm run dev

# Terminal 2: backend with seeded dev data.
YIPYAP_DEV_SEED=true \
YIPYAP_JWT_SECRET="dev-jwt-secret-not-for-production" \
YIPYAP_NOTIFICATION_KEY="$(openssl rand -hex 32)" \
  go run ./cmd/yipyap
```

The Vite dev server handles HMR for the frontend; the Go binary handles the API. For backend-only changes you can skip the frontend dev server and hit the Go server directly.

## Running tests

```bash
# Go tests (unit + integration against in-memory SQLite).
go test ./...

# Go race detector + coverage.
go test -race -coverprofile=coverage.out ./...

# Lint.
golangci-lint run
```

The frontend does not ship with a test harness in the FOSS build; UI changes are verified via manual testing and the dev server.

## Code style

- Go: `gofmt` formatting, `golangci-lint run` clean before pushing.
- Frontend: the project's Prettier configuration.
- Tests: cover new functionality; bug fixes should come with a regression test.
- Commit messages: imperative mood, explain *why* not just *what*.

## Pull request process

1. Fork the repository.
2. Create a feature branch from `main`.
3. Make changes with clear, descriptive commits.
4. Ensure tests pass and lint is clean.
5. Open a pull request against `main` and describe what your change does and why.

PRs are reviewed for correctness, test coverage, and style. A maintainer will review and merge or request changes.

## License

YipYap FOSS is licensed under **AGPL-3.0**. By contributing, you agree that your contributions will be licensed under the same terms. If you modify YipYap and offer it as a network service, you must make your modified source code available to users of that service under the AGPL-3.0.

For Pro and Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
