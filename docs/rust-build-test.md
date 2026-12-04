# Rust build and test

Rust build and test builds the calling repository with `cargo build`, runs its tests with cargo-nextest under `cargo-llvm-cov`, and uploads coverage to Codecov. Use it in CI when you want test results and a coverage report from one job.

## Usage

To build and test from a calling repository, add a job like the following:

```yaml
jobs:
  rust-build-test:
    permissions:
      contents: read
    uses: a-homelab/github-actions/.github/workflows/rust-build-test.yaml@main
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `build-options` | No | None | [Build options](https://doc.rust-lang.org/cargo/commands/cargo-build.html#options) appended to `cargo build`. They don't affect the test run, which compiles the code again. |
| `test-options` | No | None | [Test options](https://nexte.st/docs/running/#options-and-arguments) appended to the nextest command. |
| `cache-shared-key` | No | None | Cache key that [setup-rust](actions.md#setup-rust) passes to `Swatinem/rust-cache` as `shared-key`, used instead of the default job-based key. |
| `cache-key` | No | None | Cache key that setup-rust passes to `Swatinem/rust-cache` as `key`, appended to the default job-based key. |
| `cargo-registry-use-custom-github-auth` | No | `false` | Boolean. When `true`, setup-rust creates a GitHub App installation token and configures Git to send it with every request to `https://github.com/`, so cargo can fetch private Git dependencies. Needs both registry secrets. |
| `cargo-registry-github-app-owner` | No | `${{ github.repository_owner }}` | Owner of the GitHub App installation that the token is created for. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `CARGO_REGISTRY_GITHUB_CLIENT_ID` | No | Client ID of the GitHub App that setup-rust authenticates Git with. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |
| `CARGO_REGISTRY_GITHUB_APP_PRIVATE_KEY` | No | Private key of the same GitHub App. Needed when `cargo-registry-use-custom-github-auth` is `true`; the workflow doesn't check that it's set. |
| `CODECOV_TOKEN` | No | Codecov upload token. The workflow declares it optional, but it always uploads coverage and fails the job when the upload fails, so pass it. |

## Outputs

None.

## Permissions

The workflow doesn't declare `permissions:`, so its job runs with the `GITHUB_TOKEN` permissions of the calling job. Grant `contents: read`, which `actions/checkout` needs to clone the calling repository. The Actions cache needs no `permissions:` entry, Git authentication for private dependencies uses the GitHub App token, and the Codecov upload uses `CODECOV_TOKEN`, so none of them needs more from `GITHUB_TOKEN`.

## How it works

- One job, Build and test, runs on `ubuntu-latest`.
- It checks out the repository and runs [setup-rust](actions.md#setup-rust) with the cache and Git authentication inputs. setup-rust installs the stable toolchain and sccache, restores and saves the cargo cache with `Swatinem/rust-cache`, and installs `cargo-binstall`.
- [rust-build](actions.md#rust-build) runs `cargo build` followed by `build-options`.
- [rust-test](actions.md#rust-test) adds the `llvm-tools-preview` component, installs `cargo-llvm-cov` and `cargo-nextest` with `taiki-e/install-action`, and runs three commands:
  - `cargo llvm-cov --all-features --workspace --no-report nextest` followed by `test-options`, which runs the tests across the whole workspace with every feature turned on.
  - `cargo llvm-cov --no-report --doc`, which runs the doc tests.
  - `cargo llvm-cov report --doctests --codecov --output-path codecov.jso`, which writes the report.
- The workflow sets the rust-test `upload-coverage` input to `true`, so `codecov/codecov-action` always runs, with `files: lcov.info` and `fail_ci_if_error: true`.
