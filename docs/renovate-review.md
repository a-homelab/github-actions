# Renovate review

Reusable workflow that has Claude Code review each Renovate pull request: it reads the updates, their release notes, and how the repository uses what changed, then posts a verdict (`pass` or `hold`) as a PR comment. With `enforce: true` a hold or a missing verdict fails the check, so a repository's `ci-pr.yaml` gate can require it.

Claude can only hold an update. It never approves or merges anything; merging stays with a person, or with Renovate's automerge rules once a repository has them.

## How it works

```
context -> assess -> report
```

- **context** fingerprints the PR's diff with `git patch-id`. Renovate rebases its branches often, and a rebase that changes nothing keeps the fingerprint, so the job reuses an earlier `pass` for the same change instead of paying for another review. A `hold` is always reviewed again. The job also checks for the override label.
- **assess** runs Claude Code (`anthropics/claude-code-action`) on the PR's base commit with a read-only token. Claude reads the PR through `gh pr view` and `gh pr diff`, release notes through `gh release view` and `raw.githubusercontent.com`, and the repository's files, and returns a JSON verdict: `verdict`, `risk`, `summary`, `updates`, `findings`, and `actions_required`. Each finding is one change that matters to the repository, described in [Findings](#findings). A deprecation alone doesn't make a hold.
- **report** checks each finding's `fix`, turns the verdict into one PR comment, updated in place on each run, and sets the job's pass or fail and the workflow's outputs. It never runs Claude.

## Setting up a repository

### Prerequisites

- Renovate runs on the repository (see [renovate.md](renovate.md)), so its PRs come from `a-homelab-renovate[bot]` on `renovate/` branches.
- The repository can read the organization secret `CLAUDE_CODE_OAUTH_TOKEN`; add the repository to the secret's selected repositories. The token comes from `claude setup-token` and is tied to the subscription of the person who created it, so reviews count against that subscription's usage limits. It expires a year after it was created, and from then on every review returns no verdict: create a new one and set the secret again with `gh secret set CLAUDE_CODE_OAUTH_TOKEN --org a-homelab`.

To set up a repository, follow these steps:

1. Add a review guide at `.github/renovate-review.md` that tells Claude what matters in this repository: what merging does, which components need upgrade runbooks, which files configure the updated dependencies. [This repository's guide](../.github/renovate-review.md) is an example. The workflow reads the guide from the PR's base commit, so a PR can't change the instructions it is reviewed under.

2. Add the review to the repository's `.github/workflows/ci-pr.yaml`, with a final `CI` job that branch protection requires:

   ```yaml
   name: CI (pull request)

   on:
     pull_request:
       branches:
         - main
       types:
         - opened
         - synchronize
         - reopened

   permissions: {}

   jobs:
     renovate-review:
       if: >-
         github.event.pull_request.user.login == 'a-homelab-renovate[bot]' &&
         github.event.pull_request.head.repo.full_name == github.repository &&
         startsWith(github.event.pull_request.head.ref, 'renovate/')
       permissions:
         contents: read
         pull-requests: write
       uses: a-homelab/github-actions/.github/workflows/renovate-review.yaml@main
       with:
         enforce: false
       secrets:
         claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}

     ci:
       name: CI
       needs:
         - renovate-review
       if: always()
       runs-on: ubuntu-latest
       permissions: {}
       steps:
         - name: Check every job passed
           uses: re-actors/alls-green@b5b5b37504aa4183270bd3d855c52a67f212be35 # v1.3.0
           with:
             allowed-skips: renovate-review
             jobs: ${{ toJSON(needs) }}
   ```

   Add the repository's other PR checks as jobs in the same workflow and list them under `needs` of `ci`. [`alls-green`](https://github.com/re-actors/alls-green) fails `CI` when any of them fails, or is skipped without being listed in `allowed-skips`, so a job skipped by a mistaken `if:` can't pass unnoticed.

3. After a few weeks in shadow mode, when the verdicts have been right, set `enforce: true`.

Keep the Renovate condition on the job, not on the workflow's triggers. On other PRs the job is skipped by its `if:`, and `allowed-skips` lets `CI` pass. A workflow skipped by a path or branch filter leaves its checks pending, which blocks every PR that doesn't match. `edited` is left out of the triggers because Renovate rewrites its PR body on every run.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `enforce` | `false` | Fail on a hold or a missing verdict. `false` is shadow mode: the comment is posted and the check passes. |
| `model` | `claude-sonnet-5-5` | The Claude model. |
| `max-turns` | `40` | Claude Code's `--max-turns`. |
| `guide-path` | `.github/renovate-review.md` | The review guide, read when it exists. |
| `allowed-domains` | empty | Extra domains Claude can fetch, one per line, for example `artifacthub.io`. |
| `rendered-diff-artifact` | empty | An artifact from the same run with rendered output for the change, such as a Helm template diff. Claude reads it from `.renovate-review/rendered`. |
| `override-label` | `renovate-review/override` | A PR label that passes the review without running Claude. |
| `fixable-paths` | empty | Files the Renovate autofix may change, one glob per line. `*` and `?` stay within a directory, and `**` crosses directories. A finding in any other file is `manual`. |

The secret `claude-code-oauth-token` is the Claude Code OAuth token.

## Findings

A finding is one breaking change, deprecation, changed default, security fix, behaviour change, or other note, tied to the file it affects. Every field is always present, and one that doesn't apply is `null`:

| Field | Meaning |
| --- | --- |
| `id` | `f1`, `f2`, ... in the order Claude returned them. The report job assigns them. |
| `kind` | `breaking`, `deprecation`, `default-change`, `security`, `behaviour-change`, or `other`. |
| `title`, `detail` | A one-line summary, and free text. |
| `dependency`, `version` | The update and the version that introduces the change. |
| `file`, `locator` | The path from the repository root, and where in it: a YAML path such as `jobs.release.steps[0].with.app-id`, or a line. |
| `current`, `replacement` | The exact lines in `file` today, and the exact lines they must become. |
| `source_url` | The release note, changelog or `action.yml` at the new version that states the change. |
| `confidence` | `high`, `medium` or `low`. |
| `fix` | `auto` when the [Renovate autofix](renovate-autofix.md) may apply it, otherwise `manual`. |
| `check` | What proves a fix, such as `actionlint`, or `null`. |

Claude proposes `fix: auto`, and the report job keeps it only when `file`, `locator`, `current`, `replacement` and `source_url` are all set, `confidence` is `high`, `source_url` is on `https://github.com/` or `https://raw.githubusercontent.com/`, and `file` matches one of the `fixable-paths` globs. Anything else becomes `manual`, so with no `fixable-paths` every finding is manual. The comment groups the findings by kind and shows each `current` and `replacement` as a diff.

## Outputs

| Output | Meaning |
| --- | --- |
| `fixable-count` | The number of `fix: auto` findings. `0` when the verdict is missing, reused or overridden. |
| `findings` | The findings as a JSON array, after the report job's check. `[]` when `fixable-count` is `0` for one of those reasons. |

[renovate-autofix.md](renovate-autofix.md) shows how a caller passes them to autofix.

## Overriding a hold

When a person has read a held update and decides to merge it anyway, add the `renovate-review/override` label to the PR, then re-run the failed workflow. The context job reads the labels at run time, so the re-run passes without calling Claude.

## Rendered diffs

In a repository where an update changes rendered output (Helm charts in gitops or helm-charts), render the base and head in a separate job that holds no secrets, upload the result as an artifact, and pass its name as `rendered-diff-artifact`. Rendering runs the chart's templates, so it must not share a job with the Claude token.

## Security

Claude reads text that third parties control: release notes, changelogs, and the PR body. The workflow assumes some of that text tries to steer it.

- The prompt carries only the PR number and fixed paths. Claude reads the PR text itself and is told to treat it as data.
- The assess job checks out the base commit, never the PR's code, and its `GITHUB_TOKEN` can only read. Claude can run `gh pr view`, `gh pr diff`, `gh release view` and `gh release list`, read files, and fetch from `raw.githubusercontent.com` and any `allowed-domains`. It can't edit files, search the web, or run any other command.
- `allowed_bots` names only `a-homelab-renovate[bot]`. The action treats the bot as an author without write access, so it also blocks shells and package managers and reads Claude's config from the default branch.
- Only the report job can write, and it writes one comment built from the JSON verdict with `@` escaped and code spans closed safely, so the comment can't mention anyone.
- Claude's `fix: auto` is a proposal. The report job decides it with fixed rules, so autofix never starts on a finding that lacks a source, exact text, or an allowed path.
- The action and its dependencies are pinned by commit SHA.

## Cost

Each review is one Claude Code session on the token's subscription, limited to `max-turns` turns and a 20-minute timeout. A new push cancels a review in progress, and a rebase that doesn't change the diff reuses the earlier pass. If the subscription hits its usage limit, the review returns no verdict; in shadow mode that is a warning, and with `enforce: true` the PR waits for a re-run.
