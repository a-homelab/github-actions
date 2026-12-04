---
status: accepted
date: 2026-12-03
---

# Automerge Renovate PRs through an approver App

## Context

[Design 0002](../design/0002-renovate-automerge-and-feature-review.md) lets an update merge on its own when the Renovate review finds nothing a person should read.

- The org ruleset `default` requires one approving review and the `CI` check on every default branch, keeps approvals across pushes, and lets organization admins bypass. No repository has a CODEOWNERS file.
- Renovate "cannot automerge its own PR until such a review has happened". Its docs suggest letting Renovate bypass required reviews, or an approval helper App, which only Mend's hosted app provides ([Renovate: automerge](https://github.com/renovatebot/renovate/blob/main/docs/usage/key-concepts/automerge.md)).
- [Decision 0002](0002-keep-write-tokens-out-of-the-job-that-runs-claude.md) keeps write tokens out of the job that runs Claude. Approving a PR is a write.
- [Decision 0003](0003-keep-renovate-autofix-out-of-gitignoredauthors.md) keeps autofix out of `gitIgnoredAuthors` "while no Renovate PR automerges".

## Options considered

- A bypass for the Renovate App in the ruleset: no new App, but a bypass actor skips every rule, `CI` included.
- Claude approves from the review, as bo0tzz/clusterfuck and mpdavis/homelab do ([renovate-review.yaml](https://github.com/bo0tzz/clusterfuck/blob/HEAD/.github/workflows/renovate-review.yaml), [renovate-review.yml](https://github.com/mpdavis/homelab/blob/HEAD/.github/workflows/renovate-review.yml)): no new job, but a write in the job that runs Claude.
- The autofix App approves: no new App, but one identity both commits and approves code.
- A dedicated approver App, used only by the review's report job: one more App and secret.

## Decision

We will approve automergeable Renovate PRs with a dedicated App, `a-homelab-renovate-review`, from the review's report job, and let GitHub's auto-merge, turned on by Renovate's `platformAutomerge`, merge them once `CI` passes, because it keeps every ruleset rule in force and keeps the approval out of the job that runs Claude.

Autofix stays out of `gitIgnoredAuthors`. Decision 0003's condition becomes "while Renovate merges through GitHub's auto-merge": GitHub merges a fixed PR without Renovate rebuilding the branch, so the fix survives.

## Consequences

Each repository with the review installs the App and can read its client ID and key. The App needs Contents write as well as Pull requests write, because community testing found an App's approval doesn't count toward required reviews without it ([nateinaction/factory#18](https://github.com/nateinaction/factory/issues/18)); the report job's token asks only for Pull requests write. The report job dismisses the App's approval whenever an update stops qualifying, because approvals outlive pushes. A repository without the review never gets an approval, so it never automerges. Moving to Renovate's own merge, such as a merge queue Renovate drives, means revisiting 0003.
