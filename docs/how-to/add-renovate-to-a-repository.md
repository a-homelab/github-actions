# Add Renovate to a repository

Set up Renovate on an a-homelab repository so it opens update PRs, then add the Claude review, autofix, and automerge as the repository is ready for them. Each stage works on its own: you can stop after any of them.

## Prerequisites

- A `gh` login with the `admin:org` scope for a-homelab, to give the repository access to the organization's variables and secrets.
- Admin access to the repository, to change its settings.
- The repository's default branch is `main`, and the org ruleset `default` applies to it, so it requires the `Required checks passed` check.

## Step 1: Run Renovate

1. In the organization's settings, go to **GitHub Apps**, **a-homelab-renovate**, **Configure**, and add the repository to the App's installation.
2. Give the repository access to the Renovate App's client ID and private key:

   ```sh
   REPO_ID=$(gh api repos/a-homelab/REPO --jq .id)
   gh api -X PUT "orgs/a-homelab/actions/variables/RENOVATE_APP_CLIENT_ID/repositories/$REPO_ID"
   gh api -X PUT "orgs/a-homelab/actions/secrets/RENOVATE_APP_PRIVATE_KEY/repositories/$REPO_ID"
   ```

   Replace `REPO` with the repository's name. The commands add the repository without changing the other repositories' access.

3. Add a `renovate.jsonc` at the repository's root that extends the shared preset:

   ```jsonc
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["local>a-homelab/renovate-config:default.jsonc"]
   }
   ```

   Renovate skips a repository without this file, and never opens an onboarding PR.

4. Add the caller workflow from [Renovate: Usage](../renovate.md#usage) as `.github/workflows/renovate.yaml`, and merge it.
5. Run Renovate once with a dry run and debug logs, and read the log for the updates it would make:

   ```sh
   gh workflow run renovate.yaml --repo a-homelab/REPO -f dry-run=full -f log-level=debug
   ```

Renovate then runs hourly, and opens a **Dependency Dashboard** issue and its first update PRs.

## Step 2: Review Renovate PRs (optional)

1. Give the repository access to the Claude Code token:

   ```sh
   gh api -X PUT "orgs/a-homelab/actions/secrets/CLAUDE_CODE_OAUTH_TOKEN/repositories/$REPO_ID"
   ```

2. Add a review guide at `.github/renovate-review.md` that tells Claude what matters in the repository: what merging does, which components need upgrade runbooks, and which files configure which dependencies. [This repository's guide](../../.github/renovate-review.md) is an example.
3. Add the review job and the `Required checks passed` gate job to `.github/workflows/ci-pr.yaml`, as in [Renovate review: Usage](../renovate-review.md#usage). Leave out `client-id`, `reviewers`, and `app-private-key` until step 4. If the repository has other PR checks, add them as jobs in the same workflow and list them under the `Required checks passed` job's `needs`.
4. If the repository renders Helm charts, add a job that renders the base and head without secrets, uploads the result, and passes the artifact's name as `rendered-diff-artifact`.
5. Merge the changes.

The next Renovate PR gets a review comment. Leave `enforce: false` for a few weeks, and set it to `true` once the verdicts have been right, so a `hold` fails the `Required checks passed` check.

## Step 3: Fix findings automatically (optional)

1. In the organization's settings, add the repository to the **a-homelab-renovate-autofix** App's installation.
2. Give the repository access to the autofix App's client ID and private key:

   ```sh
   gh api -X PUT "orgs/a-homelab/actions/variables/RENOVATE_AUTOFIX_APP_CLIENT_ID/repositories/$REPO_ID"
   gh api -X PUT "orgs/a-homelab/actions/secrets/RENOVATE_AUTOFIX_APP_PRIVATE_KEY/repositories/$REPO_ID"
   ```

3. Choose `fixable-paths`: the files whose fixes a command can check. Add them to the review job with a YAML anchor, and add the `renovate-autofix` job, as in [Renovate autofix: Usage](../renovate-autofix.md#usage). Set `verify-run` to the command that checks those files, such as actionlint for workflows.
4. Add `.github/workflows/renovate-autofix-command.yaml` from the same section.
5. Merge the changes. The command caller works only once it's on `main`.

## Step 4: Merge clean updates automatically (optional)

To have the review App approve clean updates without merging them, do steps 1, 2 and 4 below and leave step 5's settings out of `renovate.jsonc`. GitHub's auto-merge stays off, so you merge each update yourself.

1. In the organization's settings, add the repository to the **a-homelab-renovate-review** App's installation.
2. Give the repository access to the review App's client ID and private key:

   ```sh
   gh api -X PUT "orgs/a-homelab/actions/variables/RENOVATE_REVIEW_APP_CLIENT_ID/repositories/$REPO_ID"
   gh api -X PUT "orgs/a-homelab/actions/secrets/RENOVATE_REVIEW_APP_PRIVATE_KEY/repositories/$REPO_ID"
   ```

3. In the repository's settings, under **General**, **Pull Requests**, select **Allow auto-merge**.
4. In the review job in `ci-pr.yaml`, pass `client-id: ${{ vars.RENOVATE_REVIEW_APP_CLIENT_ID }}`, `reviewers`, and the `app-private-key` secret, as in [Renovate review: Usage](../renovate-review.md#usage).
5. Add the automerge settings to `renovate.jsonc`:

   ```jsonc
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["local>a-homelab/renovate-config:default.jsonc"],
     "automerge": true,
     "minimumReleaseAge": "3 days",
     "internalChecksFilter": "strict",
     "minimumReleaseAgeBehaviour": "timestamp-optional"
   }
   ```

   Renovate then opens PRs only for releases at least 3 days old, and turns on GitHub's auto-merge for each. A release with no timestamp counts as old enough. [This repository's renovate.jsonc](../../renovate.jsonc) explains each setting.

6. Merge the changes.

The next Renovate PR the review passes with no findings is approved by `a-homelab-renovate-review[bot]` and merges once `Required checks passed` passes. Anything else waits for you; see [Handle a Renovate update that waits for you](handle-a-renovate-update-that-waits-for-you.md).

## Related topics

- [Renovate](../renovate.md), [Renovate review](../renovate-review.md), and [Renovate autofix](../renovate-autofix.md): every input and output.
- [Renovate architecture](../architecture/renovate.md): how the pieces fit together.
