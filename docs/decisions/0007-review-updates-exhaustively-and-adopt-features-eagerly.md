---
status: accepted
date: 2026-12-04
---

# Review updates exhaustively and adopt upstream features eagerly

## Context

[Design 0002](../design/0002-renovate-automerge-and-feature-review.md) added `feature` findings and left out "features that touch nothing the repository uses". The review prompt also read release notes with GitHub Actions in mind: it checks an action's `action.yml`, and treats a Helm chart, an image or an application in one sentence.

- Most updates in gitops and helm-charts are Helm charts, container images and the applications inside them. A chart and the application it packages publish separate release notes, and an image of an application, such as a linuxserver image, says little about the application's own changes.
- Helm ignores a values key it doesn't know, so a key a chart renames or removes stops working with no error, and a changed default changes the deployment with no edit in the repository.
- Ben's policy (2026-12-04): handle these updates exhaustively, and be eager to move to new features and away from deprecated ones. When upstream releases a recommended way to do something the repository configures, move to it rather than be left behind, especially when it applies here.
- A feature patch already waits for a person's `/autofix apply` ([decision 0005](0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md)), so eager adoption can't change a branch unreviewed.

## Options considered

- Keep design 0002's rule: report only features that replace something configured by hand. Fewer findings to read, and the repositories drift from upstream's recommended practice one update at a time.
- Report every new feature in the release notes: a long list for large charts, most of it for parts the repository doesn't deploy.
- Report every feature or recommended practice that applies to what the repository deploys or configures, including ones that add a recommended setting it doesn't use yet, and leave out only parts it doesn't deploy.

## Decision

We will have the review read the notes of every release an update spans, for both a chart and the application it packages, and for an image's application as well as the image, and report every feature or recommended practice that applies to what the repository deploys or configures, because Ben wants the repositories kept on upstream's current practice and a person still approves each adoption.

The review also reports anything the repository uses that the new version deprecates, whenever upstream deprecated it, not only in the releases the update spans, and reports a values key the chart no longer has as `breaking`.

## Consequences

Fewer updates pass with nothing to read, so fewer merge without Ben, and more autofix patches wait for `/autofix apply`. Reviews read more and run longer: `renovate-review.yaml` gains a `timeout-minutes` input, and a repository with large charts can raise it and `max-turns`. Each review uses more of the Claude subscription. gitops renders each affected Application before and after the change, with the diff of the upstream chart's default values, so the review checks values against the chart rather than against release notes alone.
