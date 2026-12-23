# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.3] - 2026-12-23

### Fixed

- Parse the empty prefix as `Prefix::Unit`, restoring the display/parse
  round trip for all prefixes.
- Accept Greek small letter mu (`μ`) as a micro prefix, alongside the
  existing micro sign (`µ`).

### CI

- Update the CodeQL and taiki-e/install-action GitHub Actions.

## [0.3.2] - 2026-12-15

### Added

- Add `.cargo/config.toml` to deny cargo build warnings (e.g.
  `cargo::unused_dependencies`) locally, matching the CI default set via
  `actions-rust-lang/setup-rust-toolchain`'s `CARGO_BUILD_WARNINGS`

### Fixed

- Avoid overflow when computing the scale exponent for infinite values

## [0.3.1] - 2026-10-04

### Added

- Add `AGENTS.md` with project architecture, verification, documentation, and
  release guidance for coding agents
- Add `rumdl` Markdown linting, including aligned tables and 80-column reflow

### Changed

- Consolidate local verification onto the `Makefile`, which is now the single
  definition of every task: `make check` is the pre-push gate and
  `make check-all` the pre-PR gate
- Make `README.md` the canonical long-form guide; include it directly in
  `src/lib.rs` crate documentation rather than duplicating it
- Dual-license under MIT OR Apache-2.0: correct the copyright holder in both
  LICENSE files (`u0xy` → `graelo`) and align the README license section

### Fixed

- Use standard parentheses in `format_args!` invocations in the
  `format_value!` macro: Clippy 1.99's `nonstandard_macro_braces` lint
  rejected the brace form for downstream users; expansion and output are
  unchanged
- Remove the redundant `package.homepage` from `Cargo.toml`: the new
  `cargo::redundant_homepage` manifest lint (warn-by-default on beta and
  nightly) turned into a hard error under the
  `CARGO_BUILD_WARNINGS=deny` default of
  `actions-rust-lang/setup-rust-toolchain`, failing the compatibility
  matrix on beta and nightly
- Coverage instructions now work: `make coverage` builds an HTML report with
  `cargo-llvm-cov`, replacing the obsolete nightly + grcov workflow

### Security

- Harden GitHub Actions workflows: pin third-party actions to commit SHAs,
    scope per-job permissions with least privilege, set persist-credentials:
    false, and guard caches against PR poisoning
- Apply github-actions-playbook v1.9: switch Rust toolchain setup from
  `dtolnay/rust-toolchain` to the pinned
  `actions-rust-lang/setup-rust-toolchain` with caching left to the explicit
  `actions/cache` steps, and drop the now-unneeded `.github/zizmor.yml`
  suppressions
- Use GitHub's `$` self-repository syntax for reusable workflow references
  (`$/.github/workflows/...` instead of `./.github/workflows/...`), per the
  playbook's self-repository convention
- Add zizmor and poutine for workflow and CI/CD supply-chain static analysis,
  extracted into reusable workflows with a twice-monthly scheduled caller
- Replace `ncipollo/release-action` with `gh` CLI in release workflow

### CI

- Switch test runner from `cargo test` to `cargo-nextest` with CI profile
- Remove inline cargo-deny, cargo-outdated, and cargo-pants from essentials
  workflow (audits moved to reusable workflow; cargo-outdated replaced by
  Renovate)
- Tighten release tag filter from `v*` to semver pattern
- Add Renovate for automated dependency updates with SHA pinning and automerge
- Add CODEOWNERS (`@graelo`)

## [0.3.0] - 2025-12-16

### Added

- `lossy-conversions` feature: allow `IntoF64` for `u64`, `i64`, `usize`, and
  `isize` (these conversions may lose precision for values > 2^53)
- Compile-time diagnostic to advertise the `lossy-conversions` feature when
  attempting unsupported conversions

## [0.2.3] - 2024-08-16

### Fixed

- CI: remove nightly from test matrix (rounding errors)
- Obey clippy lints

## [0.2.2] - 2023-11-08

### Fixed

- Broken doc link
- Macro docs expansion

## [0.2.1] - 2022-08-20

### Changed

- Improve GitHub Actions CI configuration

## [0.2.0] - 2022-08-07

### Breaking changes

- Remove the groupings from `bytes()`
- Force all uses of the `scale_fn` macro to have a doc string

### Added

- `bytes2()` and `bibytes2()` helpers

### Fixed

- Issue #8

## [0.1.5] - 2022-06-26

### Fixed

- Macro hygiene bug in `scale_fn`

## [0.1.4] - 2022-02-17

### Fixed

- Formatting issue for the value 0
- General formatting issue

## [0.1.3] - 2021-10-21

### Changed

- Update README

## [0.1.2] - 2021-10-21

### Added

- `number_()` helper

## [0.1.1] - 2021-10-10

### Added

- `Constraint::UnitOnly` and `bytes_()` helper

## [0.1.0] - 2021-10-10

### Added

- Initial release
- `Value` type with SI prefix scaling
- `format_value!()` macro
- Allowed prefixes and exponent clamping
- Helpers module with `bytes()`, `bibytes()`, `number()` functions

[0.3.1]: https://github.com/graelo/si-scale/compare/v0.3.0...v0.3.1
