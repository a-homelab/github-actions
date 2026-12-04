# Renovate fix

Reusable workflow that applies the [Renovate review](renovate-review.md)'s `fix: auto` findings to the Renovate PR as one commit, such as replacing an input that the new version deprecates, or adopting a new feature the way upstream's documentation recommends. Claude writes the patch without any write access, a job without Claude checks it, a second model looks for prompt injection, a person approves it when it adopts a feature or could run code or reach secrets, and a separate job commits it as the `a-homelab-renovate-autofix` GitHub App.

The design and the decisions behind it are in [docs/design/0001-renovate-autofix.md](design/0001-renovate-autofix.md).

## How it works

```
context -> agent -> verify -> detect -> [approve] -> publish
```

- **context** keeps the findings that are `fix: auto` and inside `fixable-paths`, and skips the run when there are none or when the branch has a commit by anyone other than `a-homelab-renovate[bot]`. A commit by autofix or by a person means the branch is already being handled, and Renovate has stopped updating it. The job also fails when the `renovate-autofix-approval` environment has no required reviewers, because GitHub would otherwise create the environment on first use and the approval step would pass on its own.
- **agent** runs Claude Code with a read-only token. The base commit is checked out at the workspace root, so Claude's config comes from trusted history, and the PR head is checked out in `pr-head/`, the only place Claude can edit. Claude re-reads each finding's `source_url`, applies the replacements, and returns the ids it applied and skipped. The job uploads `git diff` of `pr-head/` as an artifact. Claude never pushes.
- **verify** holds no token. It checks the patch against the findings and rejects it unless every rule in [What verify accepts](#what-verify-accepts) holds, applies it to the PR head, and runs the caller's `verify-run` commands. It also decides whether the patch needs a person: see [When a person approves](#when-a-person-approves). Its job summary shows the patch and the reasons.
- **detect** is threat detection, as in GitHub Agentic Workflows: Claude, with tools that can only read files, checks the findings, the patch and the agent's report for prompt injection, secret leaks and malicious changes. It never saw the release notes. A flag or a missing verdict fails the job, and nothing is committed.
- **approve** runs only when verify says the patch needs a person. It runs in the `renovate-autofix-approval` environment, so it starts only after a required reviewer approves. It records the approved patch in its summary.
- **publish** applies the verified patch and creates one commit on the Renovate branch through GitHub's GraphQL `createCommitOnBranch`, with a token from the autofix App. GitHub signs the commit and names the App as its author. The commit fails if the branch moved after verify. Because an App made the commit, the PR's CI runs again, including the review, which approves the fixed commit for automerge when it now passes.

### What verify accepts

- Only plain modifications of existing files: no new, deleted, renamed or binary files, and no mode changes.
- Only files that match `fixable-paths` and that an `auto` finding names.
- Never Renovate's config (`renovate.json*`, `.renovaterc*`, `.github/renovate.json*`), the review and autofix wiring (`renovate-review.yaml`, `renovate-autofix.yaml`, `ci-pr.yaml`, `.github/renovate-review.md`), agent config (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.mcp.json`), `CODEOWNERS`, `.gitattributes` or `.gitmodules`.
- Every removed line is a line of a finding's `current` for that file, and every added line is a line of its `replacement`, compared without surrounding whitespace.
- No changed line pins a version: a `uses:`, `image:`, `tag:`, `digest:`, `version:`, `appVersion:`, `targetRevision:` or `renovate-image:` key, or an `@sha256:` digest.
- The patch applies to the PR head as verified.

A patch that breaks any rule fails the job with one error per problem, and nothing is committed.

### When a person approves

A patch publishes without anyone when it passes verify and threat detection, unless it:

- applies a `feature` finding, which Ben asked to see; or
- changes a line that can run code or reach secrets: a `run`, `shell`, `uses`, `script`, `env`, `permissions`, `if`, `container`, `services`, `entrypoint`, `command` or `args` key, or a line that mentions `secrets.`, `github.token`, `GITHUB_TOKEN` or `github.event.`.

Those wait for approval before they're committed, because a commit on the PR branch runs the PR's workflows with the repository's secrets. [Decision 0005](decisions/0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md) records why.

## Renovate and a fixed PR

Autofix's commit makes Renovate treat the PR as edited, so Renovate stops updating it and the fix stays until the PR is merged or closed. If a newer release appears meanwhile, Renovate waits until then to offer it. Ticking the rebase checkbox in Renovate's comment rebuilds the branch without the fix; the rebuilt branch is reviewed, and fixed, again. [Decision 0003](decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md) explains why autofix stays out of `gitIgnoredAuthors`.

## Setting up a repository

### Prerequisites

- The repository runs the [Renovate review](renovate-review.md) from its `ci-pr.yaml`.
- The `a-homelab-renovate-autofix` App is installed on the repository, with the repository permissions it needs there: Contents write, and Workflows write where fixes change `.github/workflows/`.
- The repository can read the organization variable `RENOVATE_AUTOFIX_APP_CLIENT_ID` and the organization secret `RENOVATE_AUTOFIX_APP_PRIVATE_KEY`.
- The repository has an environment named `renovate-autofix-approval` with at least one required reviewer.

To set up a repository, follow these steps:

1. Give the repository access to the App's client ID and private key:

   ```sh
   REPO_ID=$(gh api repos/a-homelab/REPO --jq .id)
   gh api -X PUT "orgs/a-homelab/actions/variables/RENOVATE_AUTOFIX_APP_CLIENT_ID/repositories/$REPO_ID"
   gh api -X PUT "orgs/a-homelab/actions/secrets/RENOVATE_AUTOFIX_APP_PRIVATE_KEY/repositories/$REPO_ID"
   ```

   Replace `REPO` with the repository's name. The commands need a `gh` login with the `admin:org` scope.

2. Create the `renovate-autofix-approval` environment in the repository's settings, under **Environments**, and add the people who approve fixes as **Required reviewers**.

3. Pass `fixable-paths` to the review, and add a `renovate-autofix` job to `.github/workflows/ci-pr.yaml`. A YAML anchor keeps the two lists the same:

   ```yaml
   jobs:
     renovate-review:
       # ... as in renovate-review.md, plus:
       with:
         enforce: false
         fixable-paths: &fixable-paths |
           .github/workflows/*.yaml

     renovate-autofix:
       needs:
         - renovate-review
       if: ${{ !cancelled() && fromJSON(needs.renovate-review.outputs.fixable-count || '0') > 0 }}
       permissions:
         actions: read
         contents: read
         pull-requests: read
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

   Leave `renovate-autofix` out of the `CI` job's `needs`. A published fix starts a new CI run on the new commit, and an approval can wait for days, which would hold the required check open. `!cancelled()` lets the fix run after a hold, which is when a breaking change needs its migration.

Keep `fixable-paths` to files whose fixes a check in `verify-run` can prove. [This repository's ci-pr.yaml](../.github/workflows/ci-pr.yaml) is a working example.

## Approving a fix

When a fix needs a person, the PR's CI run shows **Review deployments**, and GitHub notifies the required reviewers. Open the run, read the patch, the reasons and the findings in the **Verify** job's summary and the result in **Detect threats**, and approve or reject `renovate-autofix-approval`. After an approval the fix is committed, reviewed again, and automerges on a pass. A rejected or ignored fix commits nothing; the PR stays as Renovate made it. A newer fix for the same PR replaces one still waiting for approval, and if the branch moved since verify, publishing fails and commits nothing.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `findings` | required | The review's `findings` output. |
| `client-id` | required | The autofix App's client ID. Pass `vars.RENOVATE_AUTOFIX_APP_CLIENT_ID`. |
| `fixable-paths` | required | Files a fix may change, one glob per line. Pass the review's list. |
| `verify-run` | empty | Shell commands that check the patched PR head, run in the checkout with no token, such as a linter. |
| `model` | `claude-sonnet-5-5` | The Claude model. |
| `max-turns` | `40` | Claude Code's `--max-turns`. |
| `allowed-domains` | empty | Extra domains Claude can fetch, one per line. |

The secrets are `claude-code-oauth-token`, the Claude Code OAuth token, and `app-private-key`, the autofix App's private key.

## Security

The findings come from Claude reading third-party release notes, so the workflow assumes a finding may be wrong or written by an attacker.

- Claude runs only in the agent job, whose token can only read. It can read files, edit files under `pr-head/`, run `gh pr view`, `gh pr diff`, `gh release view` and `gh release list`, and fetch from `raw.githubusercontent.com` and any `allowed-domains`. The PR head's git directory is moved out of `pr-head/` before Claude starts, so Claude can't plant git config that runs when the patch is diffed.
- The verify job never runs Claude and no step in it holds a token: its checkout keeps no credentials. The rules in [What verify accepts](#what-verify-accepts) limit a patch to the lines the findings name.
- A second model checks every patch for prompt injection, secret leaks and malicious changes, and any flag stops it. It is one more layer, not a guarantee: it can be fooled too.
- A patch that adopts a feature or could run code or reach secrets waits for a person before it exists on the branch, so it can't run in CI first.
- Only the publish job holds a write token, the autofix App's, scoped to the calling repository with Contents and Workflows write. It never runs Claude and commits only the verified patch. The commit message holds finding ids and file paths, not Claude's text.
- The review runs again on the fixed commit, so a wrong fix shows up in the next verdict.

## Cost

Each fix is one Claude Code session on the token's subscription, limited to `max-turns` turns and a 20-minute timeout, a threat-detection session of at most 10 turns, and another review of the fixed commit. Autofix runs only when the review reports at least one `fix: auto` finding, and only once per branch.
