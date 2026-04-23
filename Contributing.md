# Contributing

Thank you for your interest in contributing to YipYap FOSS. This guide covers the development workflow.

## Development Setup

Prerequisites:
- Go 1.24+
- Node.js 20+ and npm
- Git
- golangci-lint (for linting)

```bash
git clone https://github.com/YipYap-run/YipYap-FOSS.git
cd YipYap-FOSS
```

## Building from Source

```bash
# Install frontend dependencies and build
cd frontend
npm ci
npm run build
cd ..

# Build the Go binary (embeds frontend assets)
go build -o yipyap ./cmd/yipyap
```

## Running in Development

For hot-reloading during development:

```bash
# Terminal 1: frontend dev server
cd frontend && npm run dev

# Terminal 2: backend with dev seed data
YIPYAP_DEV_SEED=true go run ./cmd/yipyap
```

## Running Tests

```bash
# Go tests
go test ./...

# Frontend tests
cd frontend && npm test

# Lint
golangci-lint run
```

## Code Style

- Go code follows standard `gofmt` formatting
- Run `golangci-lint run` before submitting a PR
- Frontend code uses the project's ESLint and Prettier configuration
- Write tests for new functionality

## Pull Request Process

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes with clear, descriptive commits
4. Ensure all tests pass and linting is clean
5. Open a pull request against `main`
6. Describe what your change does and why

PRs are reviewed for correctness, test coverage, and adherence to the code style. A maintainer will review and merge or request changes.

## License

YipYap FOSS is licensed under AGPL-3.0. By contributing, you agree that your contributions will be licensed under the same terms. If you modify YipYap and offer it as a network service, you must make your modified source code available under the AGPL-3.0.

For Pro/Enterprise features, see [docs.yipyap.run](https://docs.yipyap.run).
