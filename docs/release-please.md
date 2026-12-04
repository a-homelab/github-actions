# Release Please

Runs release-please in the calling repository to open release pull requests and publish releases, then merges each release PR as soon as release-please opens or updates it. Use it in a repository that versions its releases with a release-please config and manifest.

## Usage

Call the workflow from a job that runs on pushes to your default branch:

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    permissions:
      contents: write
      pull-requests: write
    uses: a-homelab/github-actions/.github/workflows/release-please.yaml@main
    with:
      config-file: release-please-config.json
      manifest-file: .release-please-manifest.json
    secrets: inherit
```

The two file paths are examples; pass the paths of the release-please config and manifest in your repository.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `config-file` | Yes | None | Path of the release-please config file in the calling repository. |
| `manifest-file` | Yes | None | Path of the release-please manifest file in the calling repository. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `RELEASE_BOT_CLIENT_ID` | Yes | Client ID of the GitHub App that creates and merges the release PRs. |
| `RELEASE_BOT_PRIVATE_KEY` | Yes | Private key of the same GitHub App. |

The workflow reads both secrets but doesn't declare them under `workflow_call`, so you can't pass them by name. Call it with `secrets: inherit`, and make both secrets available to the calling repository as repository or organization secrets.

The App must be installed on the calling repository. The merge step uses `gh pr merge --admin`, so if the default branch has rules a fresh release PR doesn't meet yet, such as required status checks, the merge succeeds only when the App can bypass them.

## Outputs

None. The workflow doesn't pass on release-please-action's outputs, such as whether a release was created.

## Permissions

The workflow requests `contents: write` and `pull-requests: write`. A called workflow can't hold more permissions than the calling job grants, and GitHub rejects the call before anything runs if the calling job's `permissions:` block is lower, so grant both.

The App token, not `GITHUB_TOKEN`, creates the release PRs and merges them. `GITHUB_TOKEN` only checks out the repository.

## How it works

The workflow runs one job, `release`, on `ubuntu-latest`. Runs in the calling repository share the concurrency group `release` with `cancel-in-progress: false`: a new run waits for the one in progress instead of cancelling it.

- Creates an installation token for the GitHub App with [actions/create-github-app-token](https://github.com/actions/create-github-app-token), authenticating by client ID, for the App installation of the repository owner.
- Runs [googleapis/release-please-action](https://github.com/googleapis/release-please-action) with `config-file`, `manifest-file`, and the App token. Release-please opens or updates release PRs, and creates releases for release PRs that were merged.
- When release-please-action reports `prs_created` as `true`, checks out the repository and merges every PR in its `prs` output with `gh pr merge --admin --squash --delete-branch`, using the App token.
- Because the App token, not `GITHUB_TOKEN`, merges the PR, the push to the default branch starts the calling workflow again. On that run, release-please-action creates the release for the merged PR.
