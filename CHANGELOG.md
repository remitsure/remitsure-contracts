# Changelog

All notable changes to this repo are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Threat model, events reference, architecture decision records, deployment guide and glossary in `docs/`.
- Roadmap.
- Dependabot for Cargo and GitHub Actions.
- PR safety check, CODEOWNERS and a security checklist in the pull request template.

### Fixed

- Repo links in the README now point to GitHub instead of relative paths that only worked locally.

## [0.1.0]

### Added

- RemitSure contract: payee registration, admin verification, send, claim, reject and refund after the deadline.
- Events for every state change, with a test that checks the names the backend indexer depends on.
- Testnet deploy script and CI (format, clippy, tests, WASM build).
