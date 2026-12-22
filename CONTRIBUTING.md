# Contributing to event-reactor

Thank you for your interest in contributing! This document provides guidelines for developing and submitting changes.

## Getting Started

### Developer Certificate of Origin (DCO) & Commit Signing

All commits must be:
1. **GPG/SSH signed** (`-S`) -- verifies commit author identity
2. **DCO signed-off** (`-s`) -- certifies you have the right to submit

Sign commits with both `-s` and `-S`:

~~~bash
git commit -s -S -m "feat: add new feature"
~~~

### Prerequisites

- Go 1.27.5+
- [scafctl](https://github.com/oakwood-commons/scafctl)
- [golangci-lint](https://golangci-lint.run/)

### Setup

~~~bash
git clone https://github.com/oakwood-commons/event-reactor.git
cd event-reactor
go mod download
scafctl run action build
scafctl run action test
~~~

## Development Workflow

Repository tasks are defined in root `actions.yaml`.

1. Create a branch from `main`
2. Make your changes
3. Ensure formatting passes: `scafctl run action format-check`
4. Ensure lint passes: `scafctl run action lint`
5. Ensure tests pass: `scafctl run action test`
6. Verify CLI docs generation when changing commands/flags: `scafctl run action docs-check`
7. Validate `actions.yaml` if modified: `scafctl validate -f actions.yaml`
8. Commit with conventional commit messages (`git commit -s -S`)
9. Open a Pull Request (`CI / DCO`, `CI / Lint`, `CI / Test`, and `Docs Smoke Check` must pass)

Or run the full local CI pipeline in one command:

~~~bash
scafctl run action ci
~~~

## Conventional Commits

Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/):

~~~text
feat: add new capability
fix: correct input validation
docs: update README
test: add benchmark tests
ci: update workflow configuration
chore: update dependencies
~~~

## Testing

- Write table-driven tests using `testify/assert` and `testify/require`
- Run tests with `-race` enabled (`scafctl run action test`)
- Include benchmarks for performance-sensitive paths (`scafctl run action bench`)
- Target 70%+ patch coverage on new or modified code
