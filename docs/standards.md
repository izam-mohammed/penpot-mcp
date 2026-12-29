# penpot-mcp: what every change passes

Run everything: `make check`. A change is done when it passes, locally and
in CI.

## Toolchain

| What | Version | Pinned in |
| --- | --- | --- |
| Go | 1.26 (toolchain go1.26.12) | the `go` and `toolchain` lines in `go.mod` |
| Modules | Go modules | `go.sum`, committed |
| golangci-lint | v2.14.x | `Makefile` (`GOLANGCI_LINT_VERSION`), installed with `go install` |
| govulncheck | latest `golang.org/x/vuln` release | `Makefile` |
| gitleaks | v8 | `Makefile` |
| mdBook | 0.5.2 | `scripts/docs-tools`, by SHA-256 |
| lychee | 0.24.2 | `scripts/docs-tools`, by SHA-256 |
| GoReleaser | v2 (`~> v2` in the release workflow) | `.goreleaser.yaml`, `.github/workflows/release.yml` |

## Checks

| Check | Tool | Config | Command | Passing means |
| --- | --- | --- | --- | --- |
| Format | golangci-lint fmt (gofumpt, goimports) | `.golangci.yml` | `golangci-lint fmt --diff` | no diff |
| Lint | golangci-lint (govet, staticcheck, errcheck, gosec, revive) | `.golangci.yml` | `golangci-lint run` | no issues |
| Types | the Go compiler | `go.mod` | `go build ./...` | builds |
| Unit tests | `go test` | none | `go test -race ./...` | all pass |
| Coverage | `go test -coverprofile` | `scripts/coverage-floor` | `make cover` | total at or above the floor; the floor only rises, to 90 (target 95) |
| Proof scripts | POSIX `sh` + `curl` | none | `sh scripts/prove/<name>.sh` | prints `PASS` (needs the env vars; not in CI) |
| Dependency audit | govulncheck | none | `govulncheck ./...` | no reachable vulnerability |
| Secret scan | gitleaks | `.gitleaks.toml` when added | `gitleaks git --no-banner` | no findings |
| Release config | GoReleaser | `.goreleaser.yaml` | `goreleaser check` | validated (run by the release workflow before every release) |
| Docs | mdBook, then lychee `--offline --include-fragments` on the built book | `docs/book/book.toml` | `make docs` | the book builds with no warning and every local link and anchor resolves |
| Build | `go build` | none | `go build -trimpath -ldflags="-s -w" -o bin/penpot-mcp ./cmd/penpot-mcp` | builds |

`make check` runs format, lint, build, tests with coverage (`make cover`,
which prints each package lowest first), govulncheck, gitleaks and
`make docs` in that order and stops on the first failure. Raise
`scripts/coverage-floor` in the same change that adds the tests; never
lower it.

## Tests

- Unit tests sit beside the code: `internal/<pkg>/<file>_test.go`.
- Penpot is never called from unit tests. The API client is tested against
  `net/http/httptest` servers that replay recorded replies from
  `internal/<pkg>/testdata/*.json`.
- Live checks against a real Penpot account are the proof scripts and the
  `make live` target, run by hand with the env vars set. They are not in CI.
- One test: `go test -race -run TestName ./internal/<pkg>`.

## Constraints

- A small, lightweight binary: no CGO (`CGO_ENABLED=0`), static, stripped.
  A new dependency needs its line in the plan that adds it.
- Secrets (`PENPOT_ACCESS_TOKEN`, `PENPOT_MCP_URL`, `PENPOT_PASSWORD`) are
  read from the environment only, never logged, and never written to test
  data. A test asserts their absence from captured logs.

## Conventions

- Conventional Commits, lowercase subject, no dashes other than `-`, no
  attribution lines (enforced by the commit-msg hook).
- Branches: `feat/<name>`, `fix/<name>`, `plan/<name>`.
- Layout: `cmd/penpot-mcp/` (main), `internal/` (all packages), `scripts/`,
  `docs/`, `plans/`.

## CI

`.github/workflows/check.yml` runs `make check` on every push and pull
request. A red check blocks merge. `.github/workflows/release.yml` calls
the shared gate in `izam-mohammed/.github` (`ecosystem: go`) on a `v*` tag,
before anything is published: gitleaks blocks the release, the rest
(osv-scanner, semgrep, CodeQL, zizmor) report. `security.yml` runs the same
gate by hand only. Every action is pinned by full commit SHA with the version
in a comment, and each workflow has `permissions: {}` at the top with
grants per job.

`.github/workflows/pages.yml` deploys `site/` to GitHub Pages on push to
`main` (when `site/` changes) and by hand. Write permissions sit on the
deploy job only, actions are pinned by SHA, and Pages needs its source set to
GitHub Actions (`plans/12-site.md`).

## Decided

- golangci-lint v2 over separate `gofmt` + `go vet` + `staticcheck`: one
  pass, one config, bundles all three (`plans/01-first-version.md`,
  decision 4).
- govulncheck over osv-scanner: reachability-filtered, fewer false alarms
  for Go (`plans/01-first-version.md`, decision 4).
- gitleaks: already installed, scans history.
- The shared security gate over a parallel one: secrets, dependencies,
  SAST and workflow audit from one caller file, kept beside `make check`
  (`plans/13-quality-gates.md`, decision 3).
- A ratchet floor file (`scripts/coverage-floor`) over a fixed 90 % now or
  a hosted service: green on every phase, never drops
  (`plans/13-quality-gates.md`, decision 1).
- mdBook on GitHub Pages over Sphinx on Read the Docs, MkDocs Material,
  Starlight and Docusaurus: one pinned binary, no package tree, static
  output (`plans/14-docs.md`, decisions 1 and 2). lychee `--offline` checks
  the built book's links (decision 4). The tool pages are written from the
  server by `TestDocsListEveryTool`, the CLI page by `TestCLIDoc`
  (decision 3). The book is `docs/book/`; the developer references stay in
  `docs/`.
