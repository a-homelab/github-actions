---
status: accepted
date: 2026-12-03
---

# Approve autofix patches with a comment command

## Context

[Decision 0005](0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md) has a person approve an autofix patch that adopts a feature or could run code or reach secrets, before the patch reaches the PR branch, because a commit there runs the PR's workflows with the repository's secrets. It used a GitHub environment with required reviewers.

- On the Free, Pro and Team plans, environment required reviewers are "only available for public repositories" ([GitHub: deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)). a-homelab is on Team, and gitops is private.
- Approving the unfixed PR itself can't be the trigger: it satisfies the ruleset at once, and GitHub's auto-merge would merge the PR without the fix.
- Comment commands are the common way to put a person in an automation's loop: Kubernetes' Prow (`/approve`), Dependabot (`@dependabot rebase`), claude-code-action (`@claude`), and GitHub Agentic Workflows' ChatOps, where "only users with write permissions can trigger ChatOps commands" by default ([gh-aw ChatOps](https://github.com/github/gh-aw/blob/main/docs/src/content/docs/patterns/chat-ops.md)). peter-evans/slash-command-dispatch also requires `write` by default ([README](https://github.com/peter-evans/slash-command-dispatch)).

## Options considered

- An environment in public repositories only, and something else in private ones: two mechanisms to maintain.
- A label (`renovate-autofix/apply`) on the PR: one click, and only people with triage access or above can add labels, but it can't carry arguments, and it's the less common convention.
- A comment command (`/autofix apply`): the common convention, and it can later carry arguments, such as the findings to apply. Anyone can comment on a public repository, so the workflow has to check the commenter's access before acting.
- A separate fix PR for the person to merge, as gh-aw does for protected files: in these repositories several workflows run on every PR with secrets, so the patch would run before anyone approved it.
- An approval action that waits for a reply on an issue: holds a runner the whole time, which costs Actions minutes in private repositories.

## Decision

We will store a patch that needs a person as a workflow artifact, post it on the PR, and commit it only when someone with write access replies `/autofix apply`, because a comment command is the established convention for this, works the same in public and private repositories on our plan, and keeps the patch off every branch until then.

The command workflow runs from the default branch, acts only on a comment that starts with the command from a member or collaborator, confirms write access through the API, and commits only the stored patch made for the PR's current commit, so a fix prepared before a later push can't be applied.

## Consequences

The `renovate-autofix-approval` environment is gone, and each repository with autofix adds a small `issue_comment` caller workflow, which takes effect once it is on the default branch. The command is case-insensitive and ignores extra spaces, and any other `/autofix` comment gets a reply naming the right one. Applying single findings (`/autofix apply f1 f3`) would need the patch split per finding; it's left for later.
