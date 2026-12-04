# Rust build

Rust build compiles the calling repository with `cargo build` on the runner, or with `cross` for each target platform you list. Use it to confirm that the code builds, natively or for other targets.

## Usage

To build from a calling repository, add a job like the following:

```yaml
jobs:
  rust-build:
    permissions:
      contents: read
    uses: a-homelab/github-actions/.github/workflows/rust-build.yaml@main
```

To cross-compile instead, pass a JSON list of target triples, such as `targets: '["aarch64-unknown-linux-gnu"]'`, under `with:`.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `targets` | No | `[]` | JSON list of [target platforms](https://doc.rust-lang.org/rustc/platform-support.html). With the default `[]`, the Build job runs `cargo build`. With any other value, the Build (Cross) job runs `cross build` once per target. |
| `options` | No | None | [Build options](https://doc.rust-lang.org/cargo/commands/cargo-build.html#options) appended to `cargo build` or `cross build`, for example `--release --locked`. |
| `cache-shared-key` | No | None | Cache key that [setup-rust](actions.md#setup-rust) passes to `Swatinem/rust-cache` as `shared-key`, used instead of the default job-based key. Build job only. |
| `cache-key` | No | None | Cache key that setup-rust passes to `Swatinem/rust-cache` as `key`, appended to the default job-based key. Build job only. |
| `cargo-registry-use-custom-github-auth` | No | `false` | Boolean. When `true`, setup-rust creates a GitHub App installation token and configures Git to send it with every request to `https://github.com/`, so cargo can fetch private Git dependencies. Needs both secrets. Build job only. |
| `cargo-registry-github-app-owner` | No | `${{ github.repository_owner }}` | Owner of the GitHub App installation that the token is created for. Build job only. |

## Secrets

The Build (Cross) job doesn't use these secrets.

| Secret | Required | Description |
| --- | --- | --- |
| `CARGO_REGISTRY_GITHUB_CLIENT_ID` | No | Client ID of the GitHub App that setup-rust authenticates Git with. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |
| `CARGO_REGISTRY_GITHUB_APP_PRIVATE_KEY` | No | Private key of the same GitHub App. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |

## Outputs

None. The workflow doesn't upload the compiled binaries as artifacts.

## Permissions

The workflow doesn't declare `permissions:`, so its jobs run with the `GITHUB_TOKEN` permissions of the calling job. Grant `contents: read`, which `actions/checkout` needs to clone the calling repository. The Actions cache needs no `permissions:` entry, and Git authentication for private dependencies uses the GitHub App token, not `GITHUB_TOKEN`.

## How it works

- The workflow compares `targets` with the literal string `[]` and runs exactly one of two jobs on `ubuntu-latest`.
- Build runs when `targets` is `[]`. It checks out the repository, runs [setup-rust](actions.md#setup-rust) with the cache and Git authentication inputs, and runs [rust-build](actions.md#rust-build), which runs `cargo build` followed by `options`.
- Build (Cross) runs when `targets` is anything else. It's a matrix with one job per entry in `targets` and `fail-fast: false`, so one failing target doesn't cancel the others. Each job checks out the repository, runs setup-rust with its defaults, and runs [rust-build-cross](actions.md#rust-build-cross), which installs `cross` with `taiki-e/install-action` and runs `cross build --target` with the matrix target, followed by `options`.
- setup-rust installs the stable toolchain and sccache, restores and saves the cargo cache with `Swatinem/rust-cache`, and installs `cargo-binstall`.
