---
status: accepted
date: 2026-12-03
---

# Renovate autofix: Claude commits migrations onto Renovate PRs

## Summary

We will add a reusable workflow that turns the Renovate review's findings into a commit on the Renovate PR, such as replacing a deprecated input or making the migration a breaking change requires, when the review names an exact replacement. Claude writes a patch without any write access, a job with no token checks it, a person approves it, and a separate job commits it with a dedicated App. To give autofix context, the review's verdict changes from free-text lists to structured findings.

## Context and goals

The review ([renovate-review.yaml](../../.github/workflows/renovate-review.yaml), [docs](../renovate-review.md)) reads each Renovate PR and returns a JSON verdict whose `breaking_changes`, `deprecations` and `actions_required` are free text a person acts on by hand. On the create-github-app-token v3 bump, the review first missed the deprecated `app-id`; once it reported deprecations, the fix was a mechanical rename across nine files.

Renovate's own rules constrain any fix that lands on its branch:

- "If you push a new commit to a Renovate branch ... then Renovate stops all updates of that branch" [R1]. A branch counts as modified when a commit's author is not Renovate's and not in `gitIgnoredAuthors` [R2][R3].
- Renovate never keeps extra commits: it "reapplies all updates into a new commit based off of the head of the base branch", and "Each Renovate branch will always have 1 and only 1 commit" [R1]. Listing a bot in `gitIgnoredAuthors` lets Renovate rebuild the branch and drop the bot's commit; pulumi-awsx cleared the list after its bot and Renovate would "ping-pong indefinitely" [E3].
- `postUpgradeTasks` run allow-listed commands inside Renovate's own commit, so their output survives every rebuild [R2].

Autofix reads third-party release notes and changes code. Meta's Agents Rule of Two allows an agent at most two of untrusted input, sensitive access, and changing state, unless it has "human-in-the-loop approval or another reliable means of validation" [S1]; Microsoft's analysis of this action says a workflow "should never hold all three" [S2]. A pushed commit also runs this repository's CI with its secrets: bot PRs from your own branches "can get secrets", and on them Claude "can still read and edit files, commit and push" [S3].

- Goals: a reviewed, CI-tested commit on the Renovate PR for findings the review marks fixable; Claude never holds a token that can write; every commit is approved by a person before it exists on the branch.
- Non-goals: automerge (it needs an approver App and `enforce: true` first); fixing failing CI in general; majors whose migration the review cannot state exactly; changes to Renovate config or to the review and autofix workflows.

## Design

```
renovate-review (structured findings, at least one fix: auto)
  -> agent (read-only, patch) -> verify (no token) -> approval -> publish (autofix App)
```

### Structured findings in the review

The verdict gains a `findings` list, replacing `breaking_changes` and `deprecations`. Each finding has:

| Field | Purpose |
| --- | --- |
| `id` | Stable within the review, so autofix and the comment can refer to it |
| `kind` | `breaking`, `deprecation`, `default-change`, `security`, `behaviour-change`, or `other` for anything that fits none |
| `title`, `detail` | A one-line summary, and free text for whatever the review wants to say |
| `dependency`, `version` | Which update introduces it |
| `file`, `locator` | The path, and where in it: a YAML path such as `jobs.release.steps[0].with.app-id`, or a line |
| `current`, `replacement` | Exact text today, and exact text it becomes |
| `source_url` | The release note or `action.yml` at the new version that states it, on github.com or raw.githubusercontent.com |
| `confidence` | `high`, `medium` or `low` |
| `fix` | `auto` only when `file`, `locator`, `current`, `replacement` and `source_url` are set, `confidence` is `high` and `file` is in the fixable paths; otherwise `manual` |
| `check` | What proves the fix, such as `actionlint` or `helm template` with the repository's values |

Every field is always present, and one that doesn't apply is `null`, so an `other` finding can be a `title` and `detail` alone. The defined kinds are what the review prompt already asks for (removed settings, changed defaults, security fixes), so the comment can group them. `kind` never decides whether a finding is fixable; only the `fix` conditions do.

The fields come from what the precedents had to supply their agents: homeracker hands its agent a computed grammar diff and rejects any patch outside known paths [E1]; mchestr gives its risk agent the rendered Helm diff [E4]; GitHub's agentic workflows have the agent emit "structured output" that "separate permission-controlled jobs" act on [S4]. The comment renders the same findings, so the person approving a fix sees exactly what was asked for.

### The autofix workflow

A reusable `renovate-autofix.yaml`, called by a `renovate-autofix` job in each repository's `ci-pr.yaml` that needs the review and runs when the review's output counts at least one `fix: auto` finding. It skips a branch that already carries an autofix commit, so the review of a fixed branch cannot start another round. The `CI` gate does not wait for it; a published fix starts a new `CI` run on the new commit.

1. **agent**: base-commit checkout, `contents: read`, read-only `github_token`, the review's tool list (no shell, no WebSearch, fetches limited to github.com release pages and raw.githubusercontent.com). Claude gets the PR number and the `auto` findings, re-reads each `source_url` rather than trusting the review's wording, applies the replacements and uploads `git diff` as an artifact. It never pushes. homeracker rejected letting the agent push or comment because that "puts a write credential next to fetched content" [E1].
2. **verify**: no token. Applies the patch and fails unless every changed file and line is one an `auto` finding names, inside a fixed allowlist per repository (workflow `with:` inputs, Helm values files, chart templates; never `renovate.jsonc`, the review or autofix workflows, or a version pin). Then runs each finding's `check`. homeracker's equivalent ensures "the patch cannot weaken its own checks" [E1].
3. **approve**: a job bound to a `renovate-autofix` environment with Ben as required reviewer, showing the patch in the job summary.
4. **publish**: re-applies the verified patch and pushes one commit to the Renovate branch with a dedicated App (proposed `a-homelab-renovate-autofix`: Contents and Workflows write, github-actions only to start) under its own author email. A commit by an App triggers CI, so the review and `CI` run again on the fixed branch; a `GITHUB_TOKEN` push would not [E2].

### Renovate interplay

Autofix's author stays out of `gitIgnoredAuthors`, so Renovate stops updating a fixed PR and the commit survives until the PR is merged or closed. Ticking Renovate's rebase box discards the fix, as its edited-PR comment warns; the rebuilt branch is reviewed and fixed again. With automerge, homeracker's pairing of `gitIgnoredAuthors` and `rebaseWhen: conflicted` is the model [E1][E5].

### Deterministic first

Anything a command can do stays in Renovate's commit through `postUpgradeTasks` and the self-hosted `allowedCommands` [R2]: `helm dependency update` and README or schema regeneration in helm-charts. Autofix covers only what needs judgment.

### Decisions that need records

- [Land Renovate fixes as a commit on the Renovate PR](../decisions/0001-land-renovate-fixes-on-the-renovate-pr.md).
- [Keep write tokens out of the job that runs Claude](../decisions/0002-keep-write-tokens-out-of-the-job-that-runs-claude.md).
- [Keep Renovate autofix out of gitIgnoredAuthors](../decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md).

## Alternatives considered

### A separate fix PR

fredrikmork opens a `renovate-autofix/*` PR branched from the Renovate head [E2], and GitHub's agent remediation for Dependabot alerts opens its own draft PR [S5]. Both still carry the bump, so they replace the Renovate PR rather than follow it. A follow-up PR without the bump cannot hold a breaking-change migration: in gitops merging deploys, so the bump would deploy before its migration. homeracker rejected its own PR because "bump and adaptation would land separately" [E1]. A separate PR would still suit deprecations that the new version accepts, at the cost of two reviews per update.

### Claude pushes from the review job

Fewer jobs; bo0tzz's and mpdavis's reviews already let Claude approve PRs itself [E6]. Pushing from there puts untrusted input, a write token and secrets in one job, which the Rule of Two and Microsoft rule out [S1][S2].

### Listing autofix in gitIgnoredAuthors

Keeps Renovate managing the PR, but every rebuild drops the fix and reruns autofix [E3]. It pays off only with automerge, which is a non-goal.

### Triggering by a label

A person adds a `renovate-autofix` label to choose which PRs get a fix. It keeps the first weeks supervised, at a click per PR. Rejected without a stated reason; the approval step gates every push either way.

## Risks and open questions

- A finding's `replacement` comes from Claude reading untrusted text. The verify allowlist, the per-finding `check`, the approval, and the re-run review limit what a wrong or injected replacement can do.
- Workflows write lets the autofix App change any workflow in github-actions, where most fixes are workflow inputs. The verify job admits only the lines a finding names, and the approval shows the patch first. Each later repository gets only the permissions its fixes need.
- Rollout: github-actions, then helm-charts, then gitops, whose allowlist and checks need the most care.

## Updates

- 2026-12-03: built in [renovate-review.yaml](../../.github/workflows/renovate-review.yaml) and [renovate-autofix.yaml](../../.github/workflows/renovate-autofix.yaml), documented in [renovate-autofix.md](../renovate-autofix.md); not yet run end to end. Where the build differs from the design above:
  - Publish creates the commit through GraphQL `createCommitOnBranch` rather than a git push. GitHub signs it and names the App as author, so the App's own identity still marks the branch as modified for Renovate, and `expectedHeadOid` refuses the commit if the branch moved after verify.
  - Verify runs the caller's `verify-run` commands, not each finding's `check`. `check` is Claude's free text, and running it would execute text derived from release notes; the comment and the approval show it instead.
  - The context job skips a branch with any commit not by Renovate, not only autofix's, so autofix never stacks a commit on a person's.
  - The review's report job decides `fix` from the table's conditions and numbers the findings `f1`, `f2`, ..., so Claude's own `fix: auto` is a proposal.
  - The agent job uses claude-code-action's pattern for PR files: base commit at the root, PR head in `pr-head/`, the only path Claude can edit.
- 2026-12-03: the approval is a `/autofix apply` comment, not an environment ([decision 0006](../decisions/0006-approve-autofix-patches-with-a-comment-command.md)).
- 2026-12-03: a person now approves only a patch that adopts a feature or could run code or reach secrets, and a threat-detection job checks every patch ([decision 0005](../decisions/0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md)); the environment is `renovate-autofix-approval`.
- 2026-12-03: renamed from "Renovate fixer" to "Renovate autofix". [Design 0002](0002-renovate-automerge-and-feature-review.md) adds automerge, a non-goal here, and `feature` findings that autofix adopts.

## References

- [R1] Renovate, [Updating and rebasing branches](https://github.com/renovatebot/renovate/blob/main/docs/usage/updating-rebasing.md).
- [R2] Renovate, [Configuration options](https://github.com/renovatebot/renovate/blob/main/docs/usage/configuration-options.md): `gitIgnoredAuthors`, `rebaseWhen`, `postUpgradeTasks`; [self-hosted `allowedCommands`](https://github.com/renovatebot/renovate/blob/main/docs/usage/self-hosted-configuration.md).
- [R3] Renovate source, [`isBranchModified` in lib/util/git/index.ts](https://github.com/renovatebot/renovate/blob/main/lib/util/git/index.ts).
- [E1] kellerlabs/homeracker, [Let an Agent Adapt scadfmt to New OpenSCAD Nightlies](https://github.com/kellerlabs/homeracker/blob/main/docs/decisions/agent-adapts-scadfmt-to-openscad-nightly.md) (accepted 2026-09-28).
- [E2] fredrikmork/bike-condition, [renovate-agent.yml](https://github.com/fredrikmork/bike-condition/blob/main/.github/workflows/renovate-agent.yml).
- [E3] pulumi/pulumi-awsx, [renovate.json5](https://github.com/pulumi/pulumi-awsx/blob/master/renovate.json5).
- [E4] mchestr/home-cluster, [renovate-risk.yaml](https://github.com/mchestr/home-cluster/blob/HEAD/.github/workflows/renovate-risk.yaml).
- [E5] kellerlabs/homeracker, [Rebase Renovate branches only on conflict](https://github.com/kellerlabs/homeracker/blob/main/docs/decisions/rebase-renovate-branches-only-on-conflict.md) (accepted 2026-10-31).
- [E6] bo0tzz/clusterfuck, [renovate-review.yaml](https://github.com/bo0tzz/clusterfuck/blob/HEAD/.github/workflows/renovate-review.yaml); mpdavis/homelab, [renovate-review.yml](https://github.com/mpdavis/homelab/blob/HEAD/.github/workflows/renovate-review.yml).
- [S1] Meta AI, [Agents Rule of Two: A Practical Approach to AI Agent Security](https://ai.meta.com/blog/practical-ai-agent-security/) (2025-10-31).
- [S2] Microsoft Security, [Securing CI/CD in an agentic world: Claude Code GitHub action case](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case) (2026-06-05).
- [S3] anthropics/claude-code-action, [Security](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md).
- [S4] GitHub Agentic Workflows, [Safe Outputs](https://github.github.com/gh-aw/reference/safe-outputs/).
- [S5] GitHub changelog, [Dependabot alerts are now assignable to AI agents for remediation](https://github.blog/changelog/2026-04-07-dependabot-alerts-are-now-assignable-to-ai-agents-for-remediation) (2026-04-07).
