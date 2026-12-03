---
status: accepted
date: 2026-12-03
---

# Keep Renovate autofix out of gitIgnoredAuthors

## Context

The [Renovate autofix](../design/0001-renovate-autofix.md) commits onto Renovate's branch ([0001](0001-land-renovate-fixes-on-the-renovate-pr.md)), as the `a-homelab-renovate-autofix` App with its own author email. Renovate's handling of that commit depends on `gitIgnoredAuthors`:

- By default, "Renovate will treat any PR as modified if another Git author has added to the branch", and then "will not perform any further commits such as if it is conflicted or needs a version update" ([`gitIgnoredAuthors`](https://github.com/renovatebot/renovate/blob/main/docs/usage/configuration-options.md)). Its comment on such a PR offers a rebase checkbox and warns that "custom changes will be lost" ([handle-existing.ts](https://github.com/renovatebot/renovate/blob/main/lib/workers/repository/update/branch/handle-existing.ts)).
- A listed author does not count as a modification, so Renovate keeps rebuilding the branch, and a rebuild "reapplies all updates into a new commit based off of the head of the base branch", keeping "1 and only 1 commit" ([updating and rebasing](https://github.com/renovatebot/renovate/blob/main/docs/usage/updating-rebasing.md)).
- No Renovate PR in a-homelab automerges, and `rebaseWhen` is the default `auto`.

## Options considered

- Leave autofix out: Renovate freezes a fixed PR, so the fix survives until a person merges or closes it.
- List autofix: Renovate keeps updating the PR, and each rebuild drops the fix and triggers autofix again. pulumi-awsx did this with its codegen bot until "the two ping-pong indefinitely", then cleared the list ([pulumi-awsx renovate.json5](https://github.com/pulumi/pulumi-awsx/blob/master/renovate.json5)).
- List autofix and set `rebaseWhen: conflicted`, as kellerlabs/homeracker does: rebuilds happen only on conflict, so an approved fix survives merges to `main`. homeracker chose it so its PRs could automerge after one approval, and had to stop requiring up-to-date branches ([homeracker: rebase only on conflict](https://github.com/kellerlabs/homeracker/blob/main/docs/decisions/rebase-renovate-branches-only-on-conflict.md)).

## Decision

We will leave autofix's author out of `gitIgnoredAuthors` while no Renovate PR automerges, because a listed author lets Renovate rebuild the branch and drop the fix, which is the "ping-pong" pulumi-awsx documented, and the `rebaseWhen: conflicted` pairing that avoids it serves automerge, which nothing here uses.

## Consequences

A fixed PR keeps the version it was fixed for: if a newer release appears, Renovate does not update the PR until it is merged or closed. Ticking the rebase checkbox discards the fix, and the rebuilt branch is reviewed and fixed again. Adopting automerge means revisiting this record, with homeracker's pairing as the starting point.

[Decision 0004](0004-automerge-renovate-prs-through-an-approver-app.md) keeps this outcome under automerge: GitHub's auto-merge merges a fixed PR without Renovate rebuilding the branch.
