# AGENTS.md

Agent guide for `oakwood-commons/event-reactor`, a Go event-driven automation library and CLI (`er`) that listens for events, matches them with CEL expressions, and dispatches reactions via pluggable providers.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Compile all Go packages and build dist/er
scafctl run action build-cli     # Build dist/er(.exe on Windows)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action test-e2e      # Run end-to-end tests in ./test
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action docs          # Generate CLI Markdown reference into docs/event-reactor
scafctl run action docs-check    # Verify ./cmd/gen-docs runs cleanly
scafctl run action release-check # Validate .goreleaser.yaml with goreleaser check
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate `actions.yaml` after editing:

~~~bash
scafctl validate -f actions.yaml
~~~

## Package Layout

- `cmd/er/main.go`: CLI entrypoint calling `cmd.Execute()`.
- `cmd/gen-docs/main.go`: CLI reference documentation generator (`--standard` and `--custom` Hugo modes).
- `pkg/adapter/`: Event fan-out bridging listeners, CEL matchers, auth handlers, and reactors.
- `pkg/api/`: HTTP server (Gin) exposing `/events`, `/cloudevents`, `/webhook/:source`, and health probes.
- `pkg/auth/`: Outbound authentication handler registry (`static-token`, `github-token`, `github-app`, `oauth2-client-credentials`, `service-account`).
- `pkg/circuitbreaker/`: Circuit breaker for reactor fault isolation.
- `pkg/cmd/`: Cobra CLI command wiring (`er run server`, `er test`, `er mcp`, `er version`).
- `pkg/config/`: YAML server configuration loading and validation.
- `pkg/listener/`: `Listener` interface plus `generic` HTTP and `pubsub` implementations.
- `pkg/matcher/`: CEL expression compilation, caching, and event evaluation.
- `pkg/mcp/`: Model Context Protocol (MCP) server over stdio JSON-RPC.
- `pkg/message/`: Canonical `Event` model and normalization.
- `pkg/observability/`: Structured `slog` logger factory.
- `pkg/params/version/`: Build version metadata injected via `-ldflags` in release and container builds.
- `pkg/ratelimit/`: Token-bucket rate limiter.
- `pkg/reactor/`: `Provider` interface, registry, input resolution, and built-in providers (`echo`, `http`, `exec`, `log`).
- `pkg/reload/`: `fsnotify` configuration hot-reload watcher.
- `pkg/template/`: Go `text/template` rendering with custom helper functions.
- `test/`: End-to-end smoke tests and fixtures.
- `deploy/`: Kubernetes Kustomize manifests (`base` and `production`).
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`) plus `Docs Smoke Check`.
- `.github/workflows/benchmark.yml`: Pull-request `Benchmark Comparison` workflow.
- `.github/workflows/hugo.yml`: GitHub Pages Hugo documentation deployment workflow.
- `.github/workflows/release.yml`: Tag-driven cross-compile check and GoReleaser v2 signed release pipeline.

## Key Invariants

- **Domain separation**: Keep business logic inside dedicated `pkg/` domain packages rather than CLI wiring (`pkg/cmd/`) or thin HTTP handlers.
- **Concurrency and hot-reload safety**: Shared state in CEL expression caches (`pkg/matcher`), rate limiters (`pkg/ratelimit`), circuit breakers (`pkg/circuitbreaker`), and `fsnotify` hot-reload (`pkg/reload`) must remain `-race`-clean and honor `context.Context` cancellation.
- **Security and secret redaction**: Verify inbound webhook HMAC-SHA256 signatures accurately, trace untrusted event inputs reaching `exec`/`http`/template/CEL sinks, and never leak tokens or secrets into logs or error strings.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean and aligned with `.golangci.yml` (`gofumpt` + `goimports`), keep `go mod tidy` diff-free, keep `.goreleaser.yaml` passing `goreleaser check`, and keep `govulncheck ./...` free of reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ patch coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `Docs Smoke Check`.
- Follow `REVIEW.md` for code review criteria.
