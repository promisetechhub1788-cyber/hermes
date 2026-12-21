# Contributing to Hermes

Thank you for contributing! This document covers the development workflow,
testing requirements, and operational scripts you need to know about.

## Prerequisites

- [Rust](https://rustup.rs/) (stable toolchain, `wasm32v1-none` target)
- [Stellar CLI](https://developers.stellar.org/docs/tools/developer-tools/cli/install-stellar-cli)
- `sha256sum` (standard on Linux; `brew install coreutils` on macOS)

## Adding a Contract

Create a crate directly under `contracts/`, with its Cargo package name matching
the directory name (use lowercase kebab-case). The workspace's
`contracts/*` member glob automatically registers these crates; no edit to the
workspace member list is needed for a normal contract. Nested packages such as
fuzz targets are not covered by that glob and must be added explicitly to the
workspace in `Cargo.toml`.

A contract crate should expose both a Rust library and a deployable WASM
library. For example, `contracts/my-contract/Cargo.toml` can start with:

```toml
[package]
name = "my-contract"
version = "0.0.0"
edition = "2021"
publish = false

[lib]
crate-type = ["lib", "cdylib"]
doctest = false

[dependencies]
soroban-sdk = { workspace = true }

[dev-dependencies]
soroban-sdk = { workspace = true, features = ["testutils"] }
```

Add the implementation under `src/` and focused integration tests under
`tests/`. Cargo discovers standard `tests/*.rs` files automatically; follow
nearby contracts' existing test organization (commonly lifecycle,
authorization-boundary, and error-stability tests). Keep public entrypoint
names and storage keys/types compatible with existing clients unless the
change includes an explicit migration.

For each state-changing entrypoint, test a successful call and its resulting
storage state. Test invalid inputs, missing/incorrect authorization, relevant
numeric and collection boundaries, and failure paths; assert the contract's
existing typed error rather than accepting a fallback success result. Check
that a successful operation commits its state once and emits the documented
event exactly when applicable. Use checked arithmetic and explicit limits for
growing collections so boundary inputs cannot overflow, underflow, or grow
state without bound.

### Register and verify the crate

The Cargo package name is the contract name used by project scripts. Verify
Cargo discovers the new package, run its tests and formatting check, then build
the WASM artifact:

```bash
CONTRACT=my-contract
cargo metadata --no-deps --format-version 1
cargo test -p "$CONTRACT"
cargo fmt --all -- --check
cargo build -p "$CONTRACT" --release --target wasm32v1-none
```

In the `cargo metadata` output, confirm that the package appears with the name
in `CONTRACT`. The build artifact is
`target/wasm32v1-none/release/my_contract.wasm` (Cargo replaces hyphens in the
package name with underscores for the artifact filename).

No separate registry entry is needed for deployment: the deployment and
contract-sync scripts accept the Cargo package name through `CONTRACT`. If the
new contract needs its own benchmark, benchmark CI job, or other contract-
specific workflow, register it in the corresponding script or
`.github/workflows/` file as well.

## Running Tests

```bash
cargo test --workspace
```

Run a single contract's integration tests with:

```bash
cargo test -p my-contract
```

For a specific integration-test target, use
`cargo test -p my-contract --test auth_boundary -- --nocapture` (replace
`auth_boundary` with the test target's filename without `.rs`).

## Verifying Contract Sync

`scripts/verify_contract_sync.sh` checks that a locally-built WASM artifact
matches the bytecode currently deployed on staging and production. Run it after
any deployment, or before merging a release branch, to detect contract drift.

```bash
CONTRACT=markets \
STAGING_CONTRACT_ID=<staging-contract-id> \
PRODUCTION_CONTRACT_ID=<production-contract-id> \
./scripts/verify_contract_sync.sh
```

Pass `--help` for the full list of options:

```bash
./scripts/verify_contract_sync.sh --help
```

The script requires `cargo`, `stellar`, and `sha256sum` to be available on
your `PATH`. It builds the contract in release mode, fetches the deployed
bytecode via the Stellar CLI, and compares SHA-256 hashes. A non-zero exit
code means the deployed contract does not match the local build.

## Pull Request Guidelines

- Keep PRs focused on a single concern.
- All CI checks (tests + snapshot goldens) must pass before merge.
- Do not push directly to `main`; open a pull request instead.
- **For contract or core code changes, update CHANGELOG.md** in the `[Unreleased]` section describing your changes
- For contract changes, run `verify_contract_sync.sh` post-deploy and attach
  the output to your PR description.

## Updating the Changelog

If your PR modifies code in `contracts/` or `crates/`, you must update `CHANGELOG.md`:

1. Open `CHANGELOG.md` and locate the `[Unreleased]` section
2. Add your changes under the appropriate subsection:
   - **Added**: New features or contracts
   - **Changed**: Changes to existing functionality
   - **Deprecated**: Features being phased out
   - **Removed**: Removed features
   - **Fixed**: Bug fixes
   - **Security**: Security-related changes
3. Be descriptive and indicate which contract(s) are affected

Example:
```markdown
### Fixed
- **markets**: Corrected fee calculation in `place_bet` (#1234)
- **disputes**: Fixed race condition in dispute resolution

### Added
- **validators**: New validator eligibility check in initialization
```

See [Keep a Changelog](https://keepachangelog.com/) for detailed guidelines on formatting.
