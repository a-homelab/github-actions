---
status: accepted
date: 2026-12-03
---

# Renovate automerge and feature review

## Summary

Routine Renovate updates will merge on their own, and an update with something a person should read will wait for Ben. The review gains a third verdict, `review`, and a `feature` finding kind for new capabilities worth adopting, above all ones that replace something the repository already configures; autofix proposes the adoption like any other fix. When a review finds nothing to read, the report job approves the PR as a dedicated approver App, and GitHub's auto-merge, which Renovate turns on, merges it once `CI` passes. This revises [design 0001](0001-renovate-autofix.md), which listed automerge as a non-goal.

## Context and goals

Ben's policy (2026-12-03): most bumps merge without him. Breaking changes, deprecations and new features he should know about wait for him, and autofix proposes how to adopt a feature, especially one that changes something already configured. An Istio release with a new way to do what gitops configures today is the motivating case.

What stands in the way today:

- The org ruleset `default` covers every default branch: squash merges only, one approving review, code-owner review, and the `CI` check. No repository has a CODEOWNERS file, so one approval from anyone with write access satisfies the review rule. Approvals survive new pushes (`dismiss_stale_reviews_on_push: false`), and branches need not be up to date. Organization admins can bypass.
- With required reviews, "Renovate cannot automerge its own PR until such a review has happened". Renovate's docs offer two ways out: let Renovate bypass required reviews, or an approval helper App such as `renovate-approve`, which only Mend's hosted app offers [R4].
- Branch automerge is out: the ruleset requires a PR, and then "branch automerging is not possible" [R4].
- The review's verdict is `pass` or `hold`, and its finding kinds have no place for a new feature.

Precedents: bo0tzz's review sorts findings into breaking changes, deprecations, and "New features: Capabilities worth adopting (simplifies config, eliminates workarounds, improves functionality or performance)", and approves a safe update itself [E6]. mpdavis's verdict is "Safe to merge", "Review recommended" or "Do not merge as-is", and it approves only the first [E6]. mchestr gates Renovate's automerge on a risk verdict and holds a high-risk update for review [E4].

- Goals: an update with no findings merges with no click; an update with any finding a person should read waits for Ben's approval; adopting a feature arrives as an autofix patch to approve.
- Non-goals: automerging in a repository without the review; merging past a failing `CI`.

## Design

### Verdicts

| Verdict | Meaning | Merge |
| --- | --- | --- |
| `pass` | Safe as it is, nothing to read | Approved by the review App, then auto-merged |
| `review` | Safe, or safe once fixed, with findings to read | Waits for Ben |
| `hold` | Not safe as it is | Waits for Ben; fails `CI` when `enforce: true` |

The report job decides automerge with fixed rules, as it decides `fix: auto`: the verdict is `pass` and no finding has a kind other than `security`. A `pass` with any other finding becomes `review`. An override label passes the check but never approves, and a reused `pass` changes nothing.

### Feature findings

A new kind, `feature`: a capability in this update worth adopting here, because it replaces something the repository configures by hand, removes a workaround, or is upstream's recommended way to do something the repository already does. Features that touch nothing the repository uses are left out, as bo0tzz instructs [E6].

When adopting it changes existing config, the finding carries `file`, `current` and `replacement`, and `source_url` is the upstream page that recommends it. `confidence` is `high` when that page states the setting and recommends it for this use. The `fix: auto` rules are unchanged, so autofix proposes the adoption, verify limits the patch to the lines the finding names, and Ben approves it. An adoption that needs a new file or more than a replacement of named lines stays `manual`, described in `detail`.

### Approval and merge

- The shared Renovate preset sets `automerge: true` with the default `platformAutomerge`, so Renovate turns on GitHub's auto-merge when it opens a PR [R4]. It also sets `minimumReleaseAge: "3 days"` with `internalChecksFilter: "strict"`, Renovate's recommended pairing, so no branch exists until a release has aged [R5]; homeracker runs a 3-day soak [E1].
- A new App, `a-homelab-renovate-review`, with Pull requests write, installed on each repository that runs the review. Its token exists only in the report job, which never runs Claude ([decision 0002](../decisions/0002-keep-write-tokens-out-of-the-job-that-runs-claude.md)).
- The report job approves when the rules say automerge, and otherwise dismisses the App's earlier approval. Approvals survive pushes under the ruleset, so without the dismissal a new commit could merge on an old approval. Both happen before the `CI` gate finishes, and a failed call fails the job, so `CI` fails closed.
- On `review` or `hold`, the report job labels the PR `renovate-review/needs-review` and requests a review from a `reviewers` input, so GitHub notifies Ben. Renovate adds reviewers only when an automerge fails a check [R4], which a `review` does not.
- Ben's paths on a `review`: approve an autofix patch, after which the fixed commit is reviewed again and auto-merges on `pass`; or approve the PR himself, which merges it once `CI` passes.

### Renovate interplay

GitHub's auto-merge merges a fixed PR without Renovate touching the branch, so [decision 0003](../decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md)'s outcome holds: autofix stays out of `gitIgnoredAuthors`, and a fixed PR keeps its fix until it merges. homeracker listed its bot there because Renovate itself merged [E5]. Decision 0004 records this and replaces 0003's condition "while no Renovate PR automerges".

### Decisions that need records

- [Automerge Renovate PRs through an approver App](../decisions/0004-automerge-renovate-prs-through-an-approver-app.md).

## Alternatives considered

### Let Renovate bypass required reviews

Renovate's first suggestion [R4] needs no new App. A ruleset bypass actor skips every rule in the ruleset, `CI` included, so nothing but Renovate's own wait for checks would stop a merge.

### Have autofix's App approve

One App fewer. The App that commits code would also approve it, and it would need installing everywhere the review runs rather than where autofix runs.

### Let Claude approve

bo0tzz and mpdavis do [E6]. Approving is a write, and decision 0002 keeps writes out of the job that runs Claude.

### Fail `CI` on `review`

The missing approval already blocks the merge. A red check on a safe update would look like a broken one.

## Risks and open questions

- The ruleset's `require_extra_approval_for_unattributed_changes` is on and undocumented. Third-party reports say it asks for another approval when a commit's email belongs to no account [S6]. Renovate's and autofix's commits belong to their Apps; check on the first automerge.
- Whether Renovate leaves auto-merge on after autofix changes the branch is unverified; check on the first fixed PR.
- In gitops a merge deploys, so a wrong `pass` deploys with no person involved. The review, `CI`, the release age and the rule that any finding blocks are the gates. Roll out in github-actions first, then helm-charts, then gitops.
- Majors automerge too when the review finds nothing. If that is too loose, a preset rule can turn automerge off for majors.

## Updates

- 2026-12-03: the approver App is `a-homelab-renovate-review`, named after the workflow it serves. It also has Contents write: community testing found an App's approval is silently ignored for required reviews without it ([nateinaction/factory#18](https://github.com/nateinaction/factory/issues/18)). The report job's token still asks only for Pull requests write; whether that approval counts is checked on the first automerge.
- 2026-12-03: accepted by Ben and built in [renovate-review.yaml](../../.github/workflows/renovate-review.yaml), with github-actions wired in [ci-pr.yaml](../../.github/workflows/ci-pr.yaml) and [renovate.jsonc](../../renovate.jsonc); not yet run on GitHub. Where the build differs from the design above:
  - The automerge and release-age settings are in github-actions' `renovate.jsonc`, not the shared preset, so gitops and helm-charts don't change until they run the review. They move to the preset then.
  - It also sets `minimumReleaseAgeBehaviour: timestamp-optional`. Renovate's default, `timestamp-required`, never opens an update whose datasource reports no release timestamp.
  - When an update doesn't qualify, the report job also withdraws a person's approval of an earlier commit, not only the App's. Otherwise a newer Renovate commit could merge on an approval of different code.
  - GitHub's auto-merge needs the repository setting **Allow auto-merge**, which is off in every a-homelab repository today.

- 2026-12-04: [decision 0007](../decisions/0007-review-updates-exhaustively-and-adopt-features-eagerly.md) replaces the rule that leaves out features touching nothing the repository uses: the review now reports every feature or recommended practice that applies to what the repository deploys or configures, and reads the notes of every release an update spans, for a chart and the application it packages.
- 2026-12-07: gitops turned on automerge before helm-charts, with its own copy of the automerge and release-age settings. Its `renovate.jsonc` leaves Cilium, and minor or major updates of Istio, the GPU Operator, Rook and Ceph, for Ben to merge.

## References

- [R4] Renovate, [Automerge configuration and troubleshooting](https://github.com/renovatebot/renovate/blob/main/docs/usage/key-concepts/automerge.md): "Required Pull Request reviews", "Pull Requests Required", "Assignees and Reviewers".
- [R5] Renovate, [Minimum Release Age](https://github.com/renovatebot/renovate/blob/main/docs/usage/key-concepts/minimum-release-age.md): "Recommended settings".
- [E1], [E4], [E5], [E6]: as in [design 0001](0001-renovate-autofix.md#references).
- [S6] Third-party reports on `require_extra_approval_for_unattributed_changes`: [TheKevJames/dotsystem#492](https://github.com/TheKevJames/dotsystem/pull/492), [PeterShanxin/Meowcal-Sub#178](https://github.com/PeterShanxin/Meowcal-Sub/issues/178).
