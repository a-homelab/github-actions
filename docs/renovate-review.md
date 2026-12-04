# Renovate review

Has Claude Code review each Renovate pull request: the updates, their release notes, and how the repository uses what changed. It posts a verdict (`pass`, `review` or `hold`) as a PR comment, approves a clean `pass` as the `a-homelab-renovate-review` App so GitHub's auto-merge can merge it, and labels anything else and asks a person to review it. Claude never approves or merges anything itself: a job that doesn't run Claude decides with fixed rules.

To add it to a repository, follow [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md). When an update waits for you, see [Handle a Renovate update that waits for you](how-to/handle-a-renovate-update-that-waits-for-you.md). For the decision flow in diagrams, see [Renovate architecture](architecture/renovate.md).

## Usage

The review runs as a job in the repository's `ci-pr.yaml`, which ends in the `CI` gate job the org ruleset requires:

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
      client-id: ${{ vars.RENOVATE_REVIEW_APP_CLIENT_ID }}
      reviewers: benfuu
    secrets:
      claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      app-private-key: ${{ secrets.RENOVATE_REVIEW_APP_PRIVATE_KEY }}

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

Keep the Renovate condition on the job, not on the workflow's triggers. On other PRs the job is skipped by its `if:`, and `allowed-skips` lets `CI` pass; a workflow skipped by a path or branch filter would leave its checks pending and block every other PR. `edited` stays out of the triggers because Renovate rewrites its PR body on every run. [This repository's ci-pr.yaml](../.github/workflows/ci-pr.yaml) also wires in autofix.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `enforce` | No | `false` | Fail the check on a `hold` or a missing verdict. With `false`, the comment is posted and the check passes. |
| `model` | No | `claude-sonnet-5-5` | The Claude model. |
| `max-turns` | No | `40` | Claude Code's `--max-turns`. |
| `guide-path` | No | `.github/renovate-review.md` | The repository's review guide, read from the base commit when it exists. |
| `allowed-domains` | No | empty | Extra domains Claude can fetch, one per line, on top of `raw.githubusercontent.com`. |
| `rendered-diff-artifact` | No | empty | An artifact from the same run with rendered output for the change, such as a Helm template diff. Claude reads it from `.renovate-review/rendered`. |
| `override-label` | No | `renovate-review/override` | A PR label that passes the check without running Claude. |
| `fixable-paths` | No | empty | Files autofix can change, one glob per line. `*` and `?` stay within a directory, and `**` crosses directories. A finding in any other file is `manual`. |
| `client-id` | No | empty | The `a-homelab-renovate-review` App's client ID. Pass `vars.RENOVATE_REVIEW_APP_CLIENT_ID`. Empty never approves, so nothing automerges. |
| `reviewers` | No | empty | GitHub logins to request a review from when an update waits for a person, one per line. |
| `needs-review-label` | No | `renovate-review/needs-review` | The label on an update that waits for a person. |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `claude-code-oauth-token` | Yes | A Claude Code OAuth token from `claude setup-token`. Pass `secrets.CLAUDE_CODE_OAUTH_TOKEN`. |
| `app-private-key` | No | The review App's private key. Pass `secrets.RENOVATE_REVIEW_APP_PRIVATE_KEY`. Needed with `client-id`. |

The OAuth token is tied to the subscription of the person who created it, so reviews count against that subscription's usage limits. It expires a year after it was created, and from then on every review returns no verdict. To renew it, create a new one and set it with `gh secret set CLAUDE_CODE_OAUTH_TOKEN --org a-homelab`.

## Outputs

| Output | Description |
| --- | --- |
| `fixable-count` | The number of `fix: auto` findings. `0` when the verdict is missing, reused or overridden. |
| `findings` | The findings as a JSON array, after the report job's check. `[]` when `fixable-count` is `0` for one of those reasons. |
| `automerge` | `true` for a reviewed or reused `pass`: the updates the review App approves. |

[Renovate autofix](renovate-autofix.md) shows how a caller passes `fixable-count` and `findings` on.

## Permissions

The caller job grants `contents: read` and `pull-requests: write`. The `assess` job, which runs Claude, uses only read access; the `report` job uses `pull-requests: write` to comment, label, and request reviews. The review App's token, also in `report`, asks only for Pull requests write.

## How it works

The workflow runs three jobs:

- **context** fingerprints the PR's diff with `git patch-id`. With the override label, the check passes without Claude. When the diff matches the last `pass`, which happens when Renovate rebases without changing anything, the review reuses it. A `hold` is always reviewed again.
- **assess** runs Claude Code (`anthropics/claude-code-action`) on the PR's base commit with a read-only token and returns a JSON verdict: `verdict`, `risk`, `summary`, `updates`, `findings`, and `actions_required`. A new push cancels an assessment in progress.
- **report** never runs Claude. It checks the verdict and each finding with fixed rules, approves or withdraws approvals, labels the PR and requests a review when it waits for a person, posts the comment, and passes or fails the check.

## Verdicts

| Verdict | Meaning | What happens |
| --- | --- | --- |
| `pass` | Safe to merge as it is, nothing to read | The review App approves, and GitHub's auto-merge merges once `CI` passes. |
| `review` | Safe, or safe once its `fix: auto` findings are applied, with findings to read | The PR is labelled and a review is requested. It merges when a person approves it, or after an autofix commit is reviewed again and passes. |
| `hold` | Not safe as it is | As `review`; with `enforce: true`, the check also fails. |

A `pass` with any finding other than a `security` fix becomes `review`, so an update automerges only when there's nothing to read. A missing verdict is treated as a `hold`.

The org ruleset keeps approvals when new commits are pushed. So when an update doesn't qualify, the `report` job withdraws the review App's approval and any approval of an earlier commit, a person's included, before `CI` can pass. An approval of the current commit stays. If withdrawing fails, the job fails, and so does `CI`. An override label passes the check but never approves or withdraws anything.

## Findings

A finding is one breaking change, deprecation, feature worth adopting, changed default, security fix, behaviour change, or other note, tied to the file it affects. Every field is always present, and one that doesn't apply is `null`:

| Field | Description |
| --- | --- |
| `id` | `f1`, `f2`, and so on, in the order Claude returned them. The `report` job assigns them. |
| `kind` | `breaking`, `deprecation`, `feature`, `default-change`, `security`, `behaviour-change`, or `other`. A `feature` is a capability worth adopting: it replaces something the repository configures by hand, removes a workaround, or is upstream's recommended way to do something the repository already does. |
| `title`, `detail` | A one-line summary, and free text. |
| `dependency`, `version` | The update and the version that introduces the change. |
| `file`, `locator` | The path from the repository root, and where in it: a YAML path such as `jobs.release.steps[0].with.app-id`, or a line. |
| `current`, `replacement` | The exact lines in `file` today, and the exact lines they must become. |
| `source_url` | The release note, changelog or `action.yml` at the new version that states the change, or for a `feature` the upstream documentation that recommends it. |
| `confidence` | `high`, `medium` or `low`. |
| `fix` | `auto` when [Renovate autofix](renovate-autofix.md) can apply it, otherwise `manual`. |
| `check` | What proves a fix, such as `actionlint`, or `null`. |

Claude proposes `fix: auto`, and the `report` job keeps it only when `file`, `locator`, `current`, `replacement` and `source_url` are all set, `confidence` is `high`, `source_url` is on `https://github.com/` or `https://raw.githubusercontent.com/`, and `file` matches a `fixable-paths` glob. Anything else becomes `manual`, so with no `fixable-paths` every finding is manual.

## The comment

The review posts one comment per PR and updates it on every run. It gives the verdict and risk, a summary, the updates, the findings grouped by kind with each `current` and `replacement` shown as a diff, and the steps a person must take. Its last line says what happens next, such as "Approved for automerge." or "Waiting for a person's approval.". Every `@` in Claude's text is escaped, so the comment can't mention anyone.

## Review guide and rendered diffs

The review guide, `.github/renovate-review.md` by default, tells Claude what matters in the repository: what merging does, which components need upgrade runbooks, which files configure which dependencies. [This repository's guide](../.github/renovate-review.md) is an example. The workflow reads it from the PR's base commit, so a PR can't change the instructions it's reviewed under.

In a repository where an update changes rendered output, such as Helm charts, render the base and head in a separate job that holds no secrets, upload the result as an artifact, and pass its name as `rendered-diff-artifact`. Rendering runs the chart's templates, so it must not share a job with the Claude token.

## Security

Claude reads text that third parties control: release notes, changelogs, and the PR body. The workflow assumes some of that text tries to steer it.

- The prompt carries only the PR number and fixed paths. Claude reads the PR text itself and is told to treat it as data.
- The `assess` job checks out the base commit, never the PR's code. Claude can read files, run `gh pr view`, `gh pr diff`, `gh release view` and `gh release list`, and fetch from `raw.githubusercontent.com` and any `allowed-domains`. It can't edit files, search the web, or run any other command.
- `allowed_bots` names only `a-homelab-renovate[bot]`. The action treats the bot as an author without write access, so it also blocks shells and package managers and reads Claude's config from the default branch.
- Only the `report` job writes, and it decides with fixed rules, so autofix never starts on a finding that lacks a source, exact text, or an allowed path, and nothing automerges while a finding needs reading.
- The action and its dependencies are pinned by commit SHA.

## Cost

Each review is one Claude Code session on the token's subscription, limited to `max-turns` turns and a 20-minute timeout. A rebase that doesn't change the diff reuses the earlier pass. When the subscription hits its usage limit, the review returns no verdict: with `enforce: false` that's a warning, and with `enforce: true` the PR waits for a re-run.

## Related topics

- [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md)
- [Handle a Renovate update that waits for you](how-to/handle-a-renovate-update-that-waits-for-you.md)
- [Renovate autofix](renovate-autofix.md)
- [Renovate architecture](architecture/renovate.md)
