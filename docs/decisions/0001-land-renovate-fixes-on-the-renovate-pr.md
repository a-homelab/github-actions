---
status: accepted
date: 2026-12-03
---

# Land Renovate fixes as a commit on the Renovate PR

## Context

The [Renovate fixer](../design/0001-renovate-fixer.md) turns the review's `fix: auto` findings into code changes: a replaced deprecated input, or the migration a breaking change requires. Those changes have to reach `main` somehow alongside the version bump that made them necessary.

- In gitops, merging a PR deploys it. A migration that lands after its bump leaves the cluster running the new version with the old configuration until the second merge.
- Renovate rebuilds its branches from the base branch and keeps one commit per branch: it "reapplies all updates into a new commit based off of the head of the base branch" ([Renovate: updating and rebasing](https://github.com/renovatebot/renovate/blob/main/docs/usage/updating-rebasing.md)).
- Of the 13 setups surveyed for the design, 11 commit the fix onto the Renovate PR. The two that open their own PR, fredrikmork/bike-condition ([renovate-agent.yml](https://github.com/fredrikmork/bike-condition/blob/main/.github/workflows/renovate-agent.yml)) and GitHub's agent remediation of Dependabot alerts ([changelog, 2026-04-07](https://github.blog/changelog/2026-04-07-dependabot-alerts-are-now-assignable-to-ai-agents-for-remediation)), include the bump in that PR, so it replaces the Renovate PR.

## Options considered

- A commit on the Renovate PR: the bump and its fix are reviewed, tested and merged as one change. Renovate then treats the PR as edited; [0003](0003-keep-the-renovate-fixer-out-of-gitignoredauthors.md) covers that.
- A follow-up PR without the bump: the Renovate PR stays untouched, but a breaking-change migration cannot merge before or after its bump without a window where `main` is broken, and every update needs two reviews.
- A replacement PR carrying the bump: atomic like the first option, but it leaves the Renovate PR open beside it, to close by hand or by automation.

## Decision

We will land the fixer's changes as a commit on the Renovate PR, because, as kellerlabs/homeracker put it when it rejected letting its agent open its own PR, otherwise "bump and adaptation would land separately" ([homeracker decision record](https://github.com/kellerlabs/homeracker/blob/main/docs/decisions/agent-adapts-scadfmt-to-openscad-nightly.md)), and in gitops a merge is a deploy.

## Consequences

Each update is one PR with one review and one CI run of the combined change. The fixer needs a token that can push to `renovate/*` branches, kept out of the job that runs Claude by [0002](0002-keep-write-tokens-out-of-the-job-that-runs-claude.md). A fixed PR stops receiving Renovate updates until it is merged or closed ([0003](0003-keep-the-renovate-fixer-out-of-gitignoredauthors.md)).
