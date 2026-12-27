# Renovate autofix

Applies the [Renovate review](renovate-review.md)'s `fix: auto` findings to the Renovate PR as one commit, such as replacing an input the new version deprecates, or adopting a new feature the way upstream's documentation recommends. Claude writes the patch without any write access, a job without Claude checks it, a second model looks for prompt injection, and a separate job commits it as the `a-homelab-renovate-autofix` App. A patch that adopts a feature or could run code or reach secrets waits for someone to reply `/autofix apply`.

To add it to a repository, follow [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md). To apply a fix that waits for you, see [Handle a Renovate update that waits for you](how-to/handle-a-renovate-update-that-waits-for-you.md). For the decision flow in diagrams, see [Renovate architecture](architecture/renovate.md).

## Usage

Autofix has two callers. The first is a job in `ci-pr.yaml` after the review, which passes the review's outputs and shares its `fixable-paths` through a YAML anchor:

```yaml
jobs:
  renovate-review:
    # The review job, as in renovate-review.md, with:
    with:
      fixable-paths: &fixable-paths |
        .github/workflows/*.yaml

  renovate-autofix:
    needs:
      - renovate-review
    if: ${{ !cancelled() && fromJSON(needs.renovate-review.outputs.fixable-count || '0') > 0 }}
    permissions:
      actions: read
      contents: read
      pull-requests: write
    uses: a-homelab/github-actions/.github/workflows/renovate-autofix.yaml@main
    with:
      findings: ${{ needs.renovate-review.outputs.findings }}
      client-id: ${{ vars.RENOVATE_AUTOFIX_APP_CLIENT_ID }}
      fixable-paths: *fixable-paths
      verify-run: docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 -color
    secrets:
      claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      app-private-key: ${{ secrets.RENOVATE_AUTOFIX_APP_PRIVATE_KEY }}
```

Leave `renovate-autofix` out of the `Required checks passed` job's `needs`. A published fix starts a new CI run on the new commit, and a fix can wait days for approval, which would hold the required check open. `!cancelled()` lets a fix run after a `hold`, which is when a breaking change needs its migration.

The second caller, `.github/workflows/renovate-autofix-command.yaml`, runs `/autofix apply` comments:

```yaml
name: Renovate autofix command

on:
  issue_comment:
    types:
      - created

permissions: {}

jobs:
  renovate-autofix:
    if: >-
      github.event.issue.pull_request &&
      startsWith(github.event.comment.body, '/autofix') &&
      contains(fromJSON('["OWNER", "MEMBER", "COLLABORATOR"]'), github.event.comment.author_association)
    permissions:
      actions: read
      contents: read
      pull-requests: write
    uses: a-homelab/github-actions/.github/workflows/renovate-autofix.yaml@main
    with:
      client-id: ${{ vars.RENOVATE_AUTOFIX_APP_CLIENT_ID }}
    secrets:
      app-private-key: ${{ secrets.RENOVATE_AUTOFIX_APP_PRIVATE_KEY }}
```

Its `if:` only keeps other comments from starting a runner; the reusable workflow does the real checks. GitHub runs `issue_comment` workflows from the default branch, so the command caller works once it's merged.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `client-id` | Yes | | The autofix App's client ID. Pass `vars.RENOVATE_AUTOFIX_APP_CLIENT_ID`. |
| `findings` | No | `[]` | The review's `findings` output. The command caller leaves it out. |
| `fixable-paths` | No | empty | Files a fix can change, one glob per line. Pass the review's list; the command caller leaves it out. |
| `verify-run` | No | empty | Shell commands that check the patched PR head, such as a linter. They run in the checkout with no token. `$RENOVATE_AUTOFIX_BASE` holds the PR's base commit, for tools that must come from current, trusted history rather than the PR's branch, which Renovate doesn't rebase when `main` moves. Empty runs no checks. |
| `protected-pattern` | No | empty | A Python regular expression for more changed lines that need a person's `/autofix apply`, such as Helm values keys that grant privileges. See [When a person approves](#when-a-person-approves). |
| `model` | No | `claude-sonnet-5-5` | The Claude model. |
| `max-turns` | No | `40` | Claude Code's `--max-turns` for the agent. |
| `allowed-domains` | No | empty | Extra domains Claude can fetch, one per line, on top of `raw.githubusercontent.com`. |
| `runs-on` | No | empty | The runner label for every job. Empty uses the caller's `RUNS_ON` variable, or `ubuntu-latest` when the caller has none ([Self-hosted runners](actions-runner.md)). |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `app-private-key` | Yes | The autofix App's private key. Pass `secrets.RENOVATE_AUTOFIX_APP_PRIVATE_KEY`. |
| `claude-code-oauth-token` | No | The Claude Code OAuth token. Pass `secrets.CLAUDE_CODE_OAUTH_TOKEN` from `ci-pr.yaml`; the command caller leaves it out. |

## Outputs

None.

## Permissions

Both callers grant `actions: read`, to download the stored patch, `contents: read`, and `pull-requests: write`, to comment. The jobs that run Claude use only read access. The autofix App has Contents write, and Workflows write where fixes change `.github/workflows/`; only the `publish` job holds its token.

## How it works

The following outline shows the jobs, and the two ways a fix reaches `publish`:

```
context -> agent -> verify -> detect -> publish                      (no person needed)
                                     \-> request ... /autofix apply -> command -> publish
```

- **context** keeps the findings that are `fix: auto` and inside `fixable-paths`, and skips the run when there are none, or when the branch has a commit by anyone other than `a-homelab-renovate[bot]`. A commit by autofix or by a person means the branch is already handled, and Renovate has stopped updating it.
- **agent** runs Claude Code with a read-only token. The base commit is checked out at the workspace root, so Claude's config comes from trusted history, and the PR head in `pr-head/`, the only place Claude can edit. Claude re-reads each finding's `source_url`, applies the replacements, and reports the ids it applied and skipped. The job uploads the diff as the `renovate-autofix-patch` artifact.
- **verify** holds no token. It rejects the patch unless every rule in [What verify accepts](#what-verify-accepts) holds, applies it to the PR head, runs `verify-run`, and uploads `renovate-autofix-verified`. It also decides whether a person must approve; see [When a person approves](#when-a-person-approves).
- **detect** is threat detection, as in GitHub Agentic Workflows: a second Claude session that never saw the release notes, with tools that can only read files, checks the findings, the patch and the agent's report for prompt injection, secret leaks and malicious changes. A flag or a missing verdict fails the job, and nothing is committed.
- **request** runs only when a person must approve. It stores the patch as the `renovate-autofix-pending` artifact and posts it on the PR with the reasons, asking for `/autofix apply`.
- **command** runs from the command caller. It matches `/autofix apply` in the comment's first line, ignoring case and extra spaces, and replies with the right command to any other `/autofix` comment. It checks that the commenter has write access, that the PR is an open Renovate PR, and that a stored patch exists for the PR's current commit.
- **publish** runs right after `detect` when no person is needed, or after `command`. It applies the patch and creates one commit through GitHub's GraphQL `createCommitOnBranch` as the autofix App, which GitHub signs. The commit fails if the branch moved since the patch was verified. Because an App made it, CI runs again on the fixed commit, and the review checks it. On the command path, `publish` replies with the commit or the reason it failed.

## What verify accepts

- Only plain modifications of existing files: no new, deleted, renamed or binary files, and no mode changes.
- Only files that match `fixable-paths` and that an `auto` finding names.
- Never Renovate's config (`renovate.json*`, `.renovaterc*`, `.github/renovate.json*`), the review and autofix wiring (`renovate-review.yaml`, `renovate-autofix.yaml`, `ci-pr.yaml`, `.github/renovate-review.md`), agent config (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.mcp.json`), `CODEOWNERS`, `.gitattributes` or `.gitmodules`.
- Every removed line is a line of a finding's `current` for that file, and every added line is a line of its `replacement`, compared without surrounding whitespace.
- No changed line pins a version: a `uses:`, `image:`, `tag:`, `digest:`, `version:`, `appVersion:`, `targetRevision:` or `renovate-image:` key, or an `@sha256:` digest.
- Every finding the agent reports as applied shows up in the patch: each `replacement` line that isn't already in `current` is an added line. An agent that claims a fix it didn't make fails the job instead of passing with the fix missing.
- The patch applies to the PR head.

A patch that breaks any rule fails the job with one error per problem, and nothing is committed.

## When a person approves

A patch publishes without anyone when it passes `verify` and `detect`, unless it:

- applies a `feature` finding; or
- changes a line that can run code or reach secrets: a `run`, `shell`, `uses`, `script`, `env`, `permissions`, `if`, `container`, `services`, `entrypoint`, `command` or `args` key, or a line that mentions `secrets.`, `github.token`, `GITHUB_TOKEN` or `github.event.`; or
- changes a line that matches the caller's `protected-pattern`. The built-in keys are a workflow's; a repository of Helm values names its own, such as `securityContext`, `hostPath` or RBAC `rules`, whose change deploys with more privileges once merged.

Those wait, stored as an artifact and on no branch, until someone with write access replies `/autofix apply`, because a commit on the PR branch runs the PR's workflows with the repository's secrets. [Decision 0005](decisions/0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md) records why, and [decision 0006](decisions/0006-approve-autofix-patches-with-a-comment-command.md) why a comment and not an environment.

## Renovate and a fixed PR

Autofix's commit makes Renovate treat the PR as edited, so Renovate stops updating it, and the fix stays until the PR merges or closes. If a newer release appears meanwhile, Renovate offers it after that. Ticking the rebase checkbox in Renovate's comment rebuilds the branch without the fix, and the rebuilt branch is reviewed, and fixed, again. [Decision 0003](decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md) explains why autofix stays out of `gitIgnoredAuthors`.

## Security

The findings come from Claude reading third-party release notes, so the workflow assumes a finding can be wrong or written by an attacker.

- Claude runs only in the `agent` and `detect` jobs, whose tokens can only read. In `agent`, it can read files, edit files under `pr-head/`, run `gh pr view`, `gh pr diff`, `gh release view` and `gh release list`, and fetch from `raw.githubusercontent.com` and any `allowed-domains`. The PR head's git directory is moved out of `pr-head/` before Claude starts, so Claude can't plant git config that runs when the patch is diffed.
- The `verify` job never runs Claude, and no step in it holds a token: its checkout keeps no credentials.
- Threat detection checks every patch, and any flag stops it. It's one more layer, not a guarantee: a model can be fooled too.
- A patch that adopts a feature or could run code or reach secrets waits for a person before it exists on any branch, so it can't run in CI first.
- Only `publish` holds a write token, scoped to the calling repository. It never runs Claude and commits only the stored, verified patch. The commit message holds finding ids and file paths, not Claude's text.
- The review runs again on the fixed commit, so a wrong fix shows up in the next verdict.

## Cost

Each fix is one Claude Code session on the token's subscription, limited to `max-turns` turns and a 20-minute timeout, a threat-detection session of at most 10 turns, and another review of the fixed commit. Autofix runs only when the review reports at least one `fix: auto` finding, and at most once per branch.

## Related topics

- [Add Renovate to a repository](how-to/add-renovate-to-a-repository.md)
- [Handle a Renovate update that waits for you](how-to/handle-a-renovate-update-that-waits-for-you.md)
- [Renovate review](renovate-review.md)
- [Renovate architecture](architecture/renovate.md)
- [Design 0001: Renovate autofix](design/0001-renovate-autofix.md)
