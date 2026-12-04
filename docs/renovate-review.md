# Renovate review

Reusable workflow that has Claude Code review each Renovate pull request: it reads the updates, their release notes, and how the repository uses what changed, then posts a verdict (`pass`, `review` or `hold`) as a PR comment. A clean `pass` is approved by the `a-homelab-renovate-review` App, so GitHub's auto-merge merges the update once `CI` passes; anything else waits for a person, who is labelled and asked for a review. With `enforce: true` a hold or a missing verdict fails the check, so a repository's `ci-pr.yaml` gate can require it.

Claude never approves or merges anything itself. Its verdict and findings go through fixed rules in a job that doesn't run Claude, and only that job approves.

## How it works

[Renovate architecture](architecture/renovate.md) shows how this workflow fits with the others, with diagrams of every path.

```
context -> assess -> report
```

- **context** fingerprints the PR's diff with `git patch-id`. Renovate rebases its branches often, and a rebase that changes nothing keeps the fingerprint, so the job reuses an earlier `pass` for the same change instead of paying for another review. A `hold` is always reviewed again. The job also checks for the override label.
- **assess** runs Claude Code (`anthropics/claude-code-action`) on the PR's base commit with a read-only token. Claude reads the PR through `gh pr view` and `gh pr diff`, release notes through `gh release view` and `raw.githubusercontent.com`, and the repository's files, and returns a JSON verdict: `verdict`, `risk`, `summary`, `updates`, `findings`, and `actions_required`. Each finding is one change that matters to the repository, described in [Findings](#findings). A deprecation alone doesn't make a hold.
- **report** checks each finding's `fix` and the verdict, approves a clean pass or withdraws approvals (see [Verdicts and automerge](#verdicts-and-automerge)), labels the PR and requests a review when it waits for a person, turns the verdict into one PR comment, updated in place on each run, and sets the job's pass or fail and the workflow's outputs. It never runs Claude.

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

4. To automerge clean passes, follow [Turning on automerge](#turning-on-automerge).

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
| `client-id` | empty | The `a-homelab-renovate-review` App's client ID. Empty never approves, so nothing automerges. |
| `reviewers` | empty | GitHub logins to request a review from when an update waits for a person, one per line. |
| `needs-review-label` | `renovate-review/needs-review` | The label on an update that waits for a person. |

The secret `claude-code-oauth-token` is the Claude Code OAuth token, and `app-private-key` is the review App's private key.

## Verdicts and automerge

| Verdict | Meaning | What happens |
| --- | --- | --- |
| `pass` | Safe to merge as it is, nothing to read | The review App approves, and GitHub's auto-merge merges once `CI` passes. |
| `review` | Safe, or safe once its `fix: auto` findings are applied, with findings to read | The PR is labelled and a review is requested. It merges when a person approves it, or after an approved autofix commit is reviewed again and passes. |
| `hold` | Not safe as it is | As `review`; with `enforce: true` the check also fails. |

The report job decides with fixed rules. A `pass` with any finding other than a `security` fix becomes `review`, so an update automerges only when there is nothing to read. A missing verdict is treated like a hold.

The org ruleset keeps approvals when new commits are pushed. So when an update doesn't qualify, the report job withdraws the review App's approval and any approval of an earlier commit, a person's included, before `CI` can pass. An approval of the current commit stays. If withdrawing fails, the job fails, and so does `CI`.

An override label passes the check but never approves or withdraws anything, and a reused pass keeps its approval.

### Turning on automerge

1. Install the `a-homelab-renovate-review` App on the repository. It has Pull requests write, to approve and withdraw approvals, and Contents write, which an App reportedly needs for its approval to count toward the ruleset's required review. The report job's token asks only for Pull requests write.
2. Give the repository access to the organization variable `RENOVATE_REVIEW_APP_CLIENT_ID` and secret `RENOVATE_REVIEW_APP_PRIVATE_KEY`, as for the Renovate App in [renovate.md](renovate.md).
3. Turn on **Allow auto-merge** in the repository's settings, under **General**, **Pull Requests**.
4. Pass `client-id: ${{ vars.RENOVATE_REVIEW_APP_CLIENT_ID }}`, the `app-private-key` secret, and `reviewers` to the review in `ci-pr.yaml`.
5. Set `"automerge": true` in the repository's `renovate.jsonc`, with a minimum release age. [This repository's renovate.jsonc](../renovate.jsonc) shows the settings.

## Findings

A finding is one breaking change, deprecation, feature worth adopting, changed default, security fix, behaviour change, or other note, tied to the file it affects. Every field is always present, and one that doesn't apply is `null`:

| Field | Meaning |
| --- | --- |
| `id` | `f1`, `f2`, ... in the order Claude returned them. The report job assigns them. |
| `kind` | `breaking`, `deprecation`, `feature`, `default-change`, `security`, `behaviour-change`, or `other`. A `feature` is a new capability worth adopting: it replaces something the repository configures by hand, removes a workaround, or is upstream's recommended way to do something the repository already does. |
| `title`, `detail` | A one-line summary, and free text. |
| `dependency`, `version` | The update and the version that introduces the change. |
| `file`, `locator` | The path from the repository root, and where in it: a YAML path such as `jobs.release.steps[0].with.app-id`, or a line. |
| `current`, `replacement` | The exact lines in `file` today, and the exact lines they must become. |
| `source_url` | The release note, changelog or `action.yml` at the new version that states the change, or for a `feature` the upstream documentation that recommends it. |
| `confidence` | `high`, `medium` or `low`. |
| `fix` | `auto` when the [Renovate autofix](renovate-autofix.md) may apply it, otherwise `manual`. |
| `check` | What proves a fix, such as `actionlint`, or `null`. |

Claude proposes `fix: auto`, and the report job keeps it only when `file`, `locator`, `current`, `replacement` and `source_url` are all set, `confidence` is `high`, `source_url` is on `https://github.com/` or `https://raw.githubusercontent.com/`, and `file` matches one of the `fixable-paths` globs. Anything else becomes `manual`, so with no `fixable-paths` every finding is manual. The comment groups the findings by kind and shows each `current` and `replacement` as a diff.

## Outputs

| Output | Meaning |
| --- | --- |
| `fixable-count` | The number of `fix: auto` findings. `0` when the verdict is missing, reused or overridden. |
| `findings` | The findings as a JSON array, after the report job's check. `[]` when `fixable-count` is `0` for one of those reasons. |
| `automerge` | `true` for a reviewed or reused pass, the updates the review App approves. |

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
- Claude's `fix: auto` and `pass` are proposals. The report job decides both with fixed rules, so autofix never starts on a finding that lacks a source, exact text, or an allowed path, and nothing automerges while a finding needs reading.
- The review App's token exists only in the report job, and that token can only review PRs, although the App itself also has Contents write.
- The action and its dependencies are pinned by commit SHA.

## Cost

Each review is one Claude Code session on the token's subscription, limited to `max-turns` turns and a 20-minute timeout. A new push cancels a review in progress, and a rebase that doesn't change the diff reuses the earlier pass. If the subscription hits its usage limit, the review returns no verdict; in shadow mode that is a warning, and with `enforce: true` the PR waits for a re-run.
