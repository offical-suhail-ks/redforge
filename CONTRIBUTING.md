# Contributing to REDFORGE

Thanks for your interest in improving REDFORGE Engine!

## Getting set up

1. Install the stable Rust toolchain via [rustup](https://rustup.rs). `rust-toolchain.toml`
   pins the channel and required components.
2. Clone the repository and run `cargo build --workspace`.

## Before you open a pull request

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

CI runs the same checks on Windows and Linux.

## Architecture rules

- Dependencies flow **downward** (apps → runtime → subsystems → core/platform). A lower
  layer must never depend on a higher one.
- The game runtime (`redforge-runtime`, `apps/player`) must **not** depend on
  `redforge-editor` or any editor-only crate.
- Keep `unsafe` to a minimum and document every `unsafe` block with a `// SAFETY:` comment.
- Errors: `thiserror` in libraries, `anyhow` in applications and tools.
- Logging goes through `tracing`; do not use `println!` in library crates.

## Commits and PRs

- Use short, imperative commit subjects ("Add frustum culling").
- Keep PRs focused; link the issue they address.
- Update `CHANGELOG.md` under **Unreleased** for user-visible changes.

## Reporting bugs and proposing features

Use the issue templates in `.github/ISSUE_TEMPLATE`.
