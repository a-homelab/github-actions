# Renovate

Runs self-hosted Renovate against the calling repository as the `a-homelab-renovate` GitHub App. Each repository calls it from a small workflow that owns the schedule. The update rules live in the repository's `renovate.jsonc`, which extends the shared preset in [a-homelab/renovate-config](https://github.com/a-homelab/renovate-config); this workflow sets only Renovate's global, self-hosted configuration.

To add it to a repository, follow [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md). For how it fits with the review and autofix, see [Renovate architecture](architecture/renovate.md).

## Usage

The caller workflow runs on a schedule, on a config change, on ticked checkboxes, and by hand, as in this repository's `run-renovate.yaml`. Save it as `.github/workflows/renovate.yaml` in the calling repository; only this repository, where the reusable workflow already has that name, calls it `run-renovate.yaml`:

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

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `client-id` | Yes | | The `a-homelab-renovate` App's client ID. Pass `vars.RENOVATE_APP_CLIENT_ID`. |
| `log-level` | No | `info` | Renovate's `LOG_LEVEL`: `info` or `debug`. Use `debug` to see why a dependency is or isn't updated. |
| `dry-run` | No | empty | Renovate's `dryRun`: `extract`, `lookup` or `full`. Empty runs for real. |
| `repository-cache` | No | `enabled` | Renovate's `repositoryCache`: `enabled`, `disabled` or `reset`. |
| `runs-on` | No | empty | The runner label. Empty uses the caller's `RUNS_ON` variable, or `ubuntu-latest` when the caller has none ([Self-hosted runners](actions-runner.md)). |

`workflow_call` inputs can't be restricted to a list of values, so the job's first step checks `log-level`, `dry-run` and `repository-cache` and fails, naming the input, when one has any other value.

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `app-private-key` | Yes | The `a-homelab-renovate` App's private key. Pass `secrets.RENOVATE_APP_PRIVATE_KEY`. |
| `host-rules` | No | A JSON array of Renovate [`hostRules`](https://docs.renovatebot.com/configuration-options/#hostrules), such as the login for a private registry. Renovate reads it as `RENOVATE_HOST_RULES`. Leave it out when every registry is public. |

## Outputs

None.

## Permissions

The caller job can grant `permissions: {}`. Every API call uses the App's installation token, not `GITHUB_TOKEN`.

## Triggers

The job runs only for these events, so the caller can list them all without starting runs for Renovate's own edits:

| Event | What it does |
| --- | --- |
| `schedule` | The regular run. |
| `push` to `renovate.jsonc` | Applies a config change without waiting for the next scheduled run. |
| `issues: edited` | A ticked checkbox in the **Dependency Dashboard** issue takes effect at once. |
| `pull_request: edited` | A ticked checkbox in a Renovate PR, such as rebase, takes effect at once. |
| `workflow_dispatch` | A run by hand, with the caller's inputs. |

Renovate edits the dashboard and its own PRs on every run, so edit events start a run only when a person made the edit, on the dashboard issue or on a `renovate/` branch in the same repository. Forks never run it, because they have no access to the App's key.

## How it works

- **Token:** it mints an App installation token for the calling repository and `renovate-config` only. The preset repository is private, and Renovate reads it with this token. The token expires after an hour, so the job times out after 45 minutes.
- **Signed commits:** `RENOVATE_PLATFORM_COMMIT=enabled` makes Renovate commit through GitHub's API, so GitHub signs the commits as the App.
- **No onboarding:** `RENOVATE_ONBOARDING=false` with `RENOVATE_REQUIRE_CONFIG=required`. A repository without `renovate.jsonc` is skipped and never gets an onboarding PR.
- **Private registries:** a `host-rules` secret becomes `RENOVATE_HOST_RULES`; Renovate ignores the variable when it is empty. Build it in the caller from the registry's existing secrets:

  ```yaml
  secrets:
    app-private-key: ${{ secrets.RENOVATE_APP_PRIVATE_KEY }}
    host-rules: >-
      ${{ format('[{{"matchHost":"registry.example.com","username":"{0}","password":"{1}"}}]',
      secrets.REGISTRY_USERNAME, secrets.REGISTRY_PASSWORD) }}
  ```

  `format` doesn't escape JSON, so this works only for credentials without `"` or `\`.
- **One run at a time per repository:** a new run waits for the current one. Cancelling a run midway can leave a branch half-updated.
- **Repository cache:** Renovate's repository cache persists between runs in the Actions cache. Each run saves under a new key, because cache keys can't be overwritten, and the next run restores the newest. Runs started by a PR edit don't save, because their cache lands in that PR's scope.

## Schedule and cost

Renovate's maintainers recommend running hourly and leaving the timing of updates to `schedule` in the repository config. Pick a minute other than `:00`, when GitHub delays or drops scheduled runs under load.

Runs in public repositories cost no Actions minutes. A private repository's runs count against the organization's included minutes, so a private repository with a long run can use a less frequent cron.

GitHub disables a public repository's scheduled workflows after 60 days without activity. Re-enable the workflow from the repository's **Actions** tab, or run it by hand.

## Updating Renovate

The workflow pins the Renovate image by tag and digest in the `renovate-image` input of `renovatebot/github-action`, and the actions by commit SHA. Renovate's github-actions manager reads the version and digest from that input, so Renovate opens PRs for both in this repository. Keep the image in `renovate-image` as a literal: `renovate-version` takes a version without a digest, and an expression in either input can't be updated.

## Related topics

- [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md)
- [Renovate review](renovate-review.md)
- [Renovate architecture](architecture/renovate.md)
