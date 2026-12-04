# Renovate

Reusable workflow that runs self-hosted Renovate against the calling repository as the `a-homelab-renovate` GitHub App. For how it fits with the review and autofix, see [Renovate architecture](architecture/renovate.md).

Each repository runs its own Renovate job from a small caller workflow, which owns the schedule. The update rules live in the repository's `renovate.jsonc`, which extends the shared preset in [a-homelab/renovate-config](https://github.com/a-homelab/renovate-config). This workflow sets only Renovate's global, self-hosted configuration.

## Setting up a repository

### Prerequisites

- The `a-homelab-renovate` App's installation includes the repository. Add it in the organization's settings, under **GitHub Apps**, **a-homelab-renovate**, **Configure**.
- The repository has a `renovate.jsonc` at its root. The workflow skips a repository without one; it never opens an onboarding PR. See the renovate-config README for the file.

To set up a repository, follow these steps:

1. Give the repository access to the App's client ID and private key, which are an organization variable and secret:

   ```sh
   REPO_ID=$(gh api repos/a-homelab/REPO --jq .id)
   gh api -X PUT "orgs/a-homelab/actions/variables/RENOVATE_APP_CLIENT_ID/repositories/$REPO_ID"
   gh api -X PUT "orgs/a-homelab/actions/secrets/RENOVATE_APP_PRIVATE_KEY/repositories/$REPO_ID"
   ```

   Replace `REPO` with the repository's name. The commands need a `gh` login with the `admin:org` scope, and they add the repository without changing the others' access.

2. Add `.github/workflows/renovate.yaml` to the repository:

   ```yaml
   name: Renovate

   on:
     schedule:
       - cron: "17 * * * *"
     push:
       branches:
         - main
       paths:
         - renovate.jsonc
     issues:
       types:
         - edited
     pull_request:
       types:
         - edited
     workflow_dispatch:
       inputs:
         log-level:
           description: Renovate log level
           type: choice
           default: info
           options:
             - info
             - debug
         dry-run:
           description: Dry run mode (off runs for real)
           type: choice
           default: "off"
           options:
             - "off"
             - extract
             - lookup
             - full
         repository-cache:
           description: Repository cache
           type: choice
           default: enabled
           options:
             - enabled
             - disabled
             - reset

   permissions: {}

   jobs:
     renovate:
       uses: a-homelab/github-actions/.github/workflows/renovate.yaml@main
       with:
         client-id: ${{ vars.RENOVATE_APP_CLIENT_ID }}
         log-level: ${{ inputs.log-level || 'info' }}
         dry-run: ${{ inputs.dry-run != 'off' && inputs.dry-run || '' }}
         repository-cache: ${{ inputs.repository-cache || 'enabled' }}
       secrets:
         app-private-key: ${{ secrets.RENOVATE_APP_PRIVATE_KEY }}
   ```

3. Run it once by hand with **dry-run** set to `full` and **log-level** set to `debug`, and read the log for the updates it would make:

   ```sh
   gh workflow run renovate.yaml --repo a-homelab/REPO -f dry-run=full -f log-level=debug
   ```

This repository runs Renovate on itself the same way, from [`run-renovate.yaml`](../.github/workflows/run-renovate.yaml), which calls the workflow by its local path.

## Schedule and cost

Renovate's maintainers recommend running hourly and leaving the timing of updates to `schedule` in the repository config. Pick a minute other than `:00`, when GitHub delays or drops scheduled runs under load.

Runs in public repositories cost no Actions minutes. A private repository's runs count against the organization's included minutes, so a private repository with a long run can use a less frequent cron.

GitHub disables a public repository's scheduled workflows after 60 days without activity. Re-enable the workflow from the repository's **Actions** tab, or run it by hand.

## Triggers

| Event | What it does |
| --- | --- |
| `schedule` | The regular run. |
| `push` to `renovate.jsonc` | Applies a config change without waiting for the next scheduled run. |
| `issues: edited` | A ticked checkbox in the **Dependency Dashboard** issue takes effect at once. |
| `pull_request: edited` | A ticked checkbox in a Renovate PR, such as rebase, takes effect at once. |
| `workflow_dispatch` | A run by hand, with the inputs in [Inputs](#inputs). |

Renovate edits the dashboard and its own PRs on every run, so the workflow only runs for edits by a person, on the dashboard issue or a `renovate/` branch in the same repository. Forks never run it, because they have no access to the App's key.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `client-id` | required | The App's client ID, `vars.RENOVATE_APP_CLIENT_ID`. |
| `log-level` | `info` | Renovate's `LOG_LEVEL`: `info` or `debug`. Use `debug` to see why a dependency is or isn't updated. |
| `dry-run` | empty | Renovate's `dryRun`: `extract`, `lookup` or `full`. Empty runs for real. |
| `repository-cache` | `enabled` | Renovate's `repositoryCache`: `enabled`, `disabled` or `reset`. |
| `runs-on` | `ubuntu-latest` | The runner. |

The secret `app-private-key` is the App's private key, `secrets.RENOVATE_APP_PRIVATE_KEY`.

`workflow_call` inputs can't be restricted to a list of values, so the job's first step checks `log-level`, `dry-run` and `repository-cache` and fails, naming the input, when one has any other value.

## What the workflow sets

- **Token.** It mints an App installation token for the calling repository and `renovate-config` only. The preset repository is private, and Renovate reads it with this token. The token expires after an hour, so the job times out after 45 minutes.
- **Signed commits.** `RENOVATE_PLATFORM_COMMIT=enabled` makes Renovate commit through GitHub's API, so GitHub signs the commits as the App.
- **No onboarding.** `RENOVATE_ONBOARDING=false` with `RENOVATE_REQUIRE_CONFIG=required`.
- **One run at a time per repository.** A new run waits for the current one. Cancelling a run midway can leave a branch half-updated.
- **Repository cache.** Renovate's repository cache persists between runs in the Actions cache. Each run saves under a new key, because cache keys can't be overwritten, and the next run restores the newest. Runs started by a PR edit don't save, because their cache lands in that PR's scope.
- **No `GITHUB_TOKEN` permissions.** Every API call uses the App token.

## Updating Renovate

The workflow pins the Renovate image by tag and digest in the `renovate-image` input of `renovatebot/github-action`, and the actions by commit SHA. Renovate's github-actions manager reads the version and digest from that input, so Renovate opens PRs for both in this repository. Keep the image in `renovate-image` as a literal: `renovate-version` takes a version without a digest, and an expression in either input can't be updated.
