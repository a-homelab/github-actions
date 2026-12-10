# github-actions

Shared GitHub Actions workflows and composite actions for a-homelab repositories: Renovate, container builds, and Rust CI.

Built for a-homelab's own repositories; other projects can read and copy it, but nothing here is versioned for them.

## Usage

Call a reusable workflow from a job, or a composite action from a step, at `@main`:

```yaml
jobs:
  build:
    permissions:
      contents: read
      packages: write
      id-token: write
    uses: a-homelab/github-actions/.github/workflows/build-push-container.yaml@main
    with:
      service-name: example
```

Every caller tracks `main`, so a change merged here reaches each caller on its next run. Each workflow's page lists its inputs, secrets, outputs, and the permissions the calling job must grant.

Jobs run on the caller's `RUNS_ON` variable, or on `ubuntu-latest` when the caller has none. Private repositories set it to the homelab's self-hosted runners; [Self-hosted runners](docs/actions-runner.md) explains the setup and builds their image from `images/actions-runner/`.

## Reusable workflows

| Workflow | What it does |
| --- | --- |
| [`build-push-container.yaml`](docs/build-push-container.md) | Builds single- or multi-platform container images and pushes them to GHCR, ECR, or both. |
| [`renovate.yaml`](docs/renovate.md) | Runs self-hosted Renovate against the calling repository. |
| [`renovate-review.yaml`](docs/renovate-review.md) | Has Claude review each Renovate PR, approves clean updates for automerge, and flags the rest. |
| [`renovate-autofix.yaml`](docs/renovate-autofix.md) | Commits the migrations the review finds, after verification and, for risky changes, your approval. |
| [`pr-check.yaml`](docs/pr-check.md) | Fails when a PR's title or body doesn't match a regular expression. |
| [`release-please.yaml`](docs/release-please.md) | Runs release-please and merges each release PR. |
| [`rust-check.yaml`](docs/rust-check.md) | Runs `cargo check` and `cargo audit`. |
| [`rust-lint.yaml`](docs/rust-lint.md) | Runs `cargo fmt` and Clippy. |
| [`rust-build.yaml`](docs/rust-build.md) | Builds with `cargo build`, or with `cross` for each target. |
| [`rust-build-test.yaml`](docs/rust-build-test.md) | Builds, runs tests with coverage, and uploads it to Codecov. |
| [`short-sha.yaml`](docs/short-sha.md) | Returns the short SHA of the commit that started the run. |

The other files in `.github/workflows/` run on this repository itself: `ci-pr.yaml` is its pull request CI, `run-renovate.yaml` and `renovate-autofix-command.yaml` call the Renovate workflows, the `test-*.yaml` workflows test the container build and `filter-matrix`, and `actions-runner-image.yaml` publishes the self-hosted runner image.

## Composite actions

The actions in `actions/` are building blocks for the workflows, and some are useful on their own: `build-push-container`, `compute-image-tags`, `filter-matrix`, `login-ecr`, `setup-python`, `setup-rust`, `short-sha`, and the `rust-*` steps. [Composite actions](docs/actions.md) documents each one.

## Documentation

- [Add Renovate to a repository](docs/how-to/add-renovate-to-a-repository.md) and [Handle a Renovate update that waits for you](docs/how-to/handle-a-renovate-update-that-waits-for-you.md)
- [Renovate architecture](docs/architecture/renovate.md): how the Renovate workflows fit together
- [Self-hosted runners](docs/actions-runner.md): where jobs run, and the runner image
- [Design docs](docs/design/) and [decision records](docs/decisions/): why things are the way they are

## Contributing

This repository serves a-homelab's own projects, and pull requests from outside aren't accepted. [AGENTS.md](AGENTS.md) lists the checks every change must pass.

## License

[Apache-2.0](LICENSE)
