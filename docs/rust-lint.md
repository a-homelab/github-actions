# Rust lint

Rust lint checks the calling repository's Rust formatting with `cargo fmt` and lints it with Clippy, failing on any warning. Use it in pull request CI to keep formatting and lint findings out of the default branch.

## Usage

To lint from a calling repository, add a job like the following:

```yaml
jobs:
  rust-lint:
    permissions:
      contents: read
    uses: a-homelab/github-actions/.github/workflows/rust-lint.yaml@main
```

## Inputs

All inputs apply to both jobs, Format and Lint.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `cache-shared-key` | No | None | Cache key that [setup-rust](actions.md#setup-rust) passes to `Swatinem/rust-cache` as `shared-key`, used instead of the default job-based key. |
| `cache-key` | No | None | Cache key that setup-rust passes to `Swatinem/rust-cache` as `key`, appended to the default job-based key. |
| `cargo-registry-use-custom-github-auth` | No | `false` | Boolean. When `true`, setup-rust creates a GitHub App installation token and configures Git to send it with every request to `https://github.com/`, so cargo can fetch private Git dependencies. Needs both secrets. |
| `cargo-registry-github-app-owner` | No | `${{ github.repository_owner }}` | Owner of the GitHub App installation that the token is created for. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `CARGO_REGISTRY_GITHUB_CLIENT_ID` | No | Client ID of the GitHub App that setup-rust authenticates Git with. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |
| `CARGO_REGISTRY_GITHUB_APP_PRIVATE_KEY` | No | Private key of the same GitHub App. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |

## Outputs

None.

## Permissions

The workflow doesn't declare `permissions:`, so its jobs run with the `GITHUB_TOKEN` permissions of the calling job. Grant `contents: read`, which `actions/checkout` needs to clone the calling repository. The Actions cache needs no `permissions:` entry, and Git authentication for private dependencies uses the GitHub App token, not `GITHUB_TOKEN`.

## How it works

- Two jobs, Format and Lint, run in parallel on `ubuntu-latest`.
- Each job checks out the repository and runs [setup-rust](actions.md#setup-rust) with the workflow's inputs. setup-rust installs the stable toolchain and sccache, restores and saves the cargo cache with `Swatinem/rust-cache`, and installs `cargo-binstall`.
- Format runs `cargo fmt --all -- --check`, which fails when any file in the workspace isn't formatted.
- Lint runs `cargo clippy -- -D warnings`, which turns every Clippy warning into an error. The command has no `--all-targets` or `--all-features`, so Clippy lints the default targets with the default features.
- The commands run inline in the workflow, not through the [rust-format](actions.md#rust-format) and [rust-lint](actions.md#rust-lint) actions, which run the same commands.
