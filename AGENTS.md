# AGENTS.md

This repository owns the Ferret v2 CLI. Ferret Core owns language and runtime
semantics. Specs owns portable manifest validation. Barn owns Registry APIs
and publication preparation. The CLI owns user interaction and project writes.

- Start with [ownership and task routing](docs/maintainers/development.md#where-to-start-by-task)
  and follow the relevant subsystem and Go conventions in the
  [development guide](docs/maintainers/development.md#go-type-and-file-structure-rules).
- The interactive debugger supports the built-in runtime and a Wire host for a
  local FQL file. See [supported debugger inputs](README.md#debugging) and
  [debugger rules](docs/maintainers/development.md#debugger-cli-rules).
- Select checks using [local verification](docs/maintainers/development.md#verification).
  Use `go.mod`, `Makefile`, the current workflows, and `.goreleaser.yml` for
  dependency, command, and release details.
- Review the complete change with [REVIEW.md](REVIEW.md) and report what ran.

Preserve command names, flags, configuration, status codes, and output
streams unless the task changes the contract. Keep runtime selection explicit.
Stage multi-file project changes and preserve unrelated user content.
