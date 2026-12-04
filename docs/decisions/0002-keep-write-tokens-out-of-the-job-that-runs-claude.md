---
status: accepted
date: 2026-12-03
---

# Keep write tokens out of the job that runs Claude

## Context

The [Renovate autofix](../design/0001-renovate-autofix.md) has Claude read third-party text (release notes, changelogs, the PR body) and produce code changes that must end up as a commit on a Renovate branch ([0001](0001-land-renovate-fixes-on-the-renovate-pr.md)).

- Meta's Agents Rule of Two: agents "must satisfy no more than two" of processing untrustworthy inputs, access to sensitive systems or private data, and changing state or communicating externally, and otherwise need "human-in-the-loop approval or another reliable means of validation" ([Meta AI, 2025-10-31](https://ai.meta.com/blog/practical-ai-agent-security/)).
- Microsoft's analysis of anthropics/claude-code-action, in which the agent read the workflow's `ANTHROPIC_API_KEY` from `/proc/self/environ`: "An AI-powered workflow should never hold all three" of those capabilities, and "Scope every token to the minimum permissions the workflow needs" ([Microsoft Security, 2026-06-05](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case)).
- On a bot's PR from a branch in the repository, runs "can get secrets", and Claude "can still read and edit files, commit and push" even with `restrict_untrusted_prs` ([claude-code-action security](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)).
- The [Renovate review](../renovate-review.md) already runs Claude with a read-only token and leaves all writing to a deterministic job.

## Options considered

- Claude pushes from its own job: the fewest jobs, as in reviews where Claude approves PRs itself ([bo0tzz/clusterfuck](https://github.com/bo0tzz/clusterfuck/blob/HEAD/.github/workflows/renovate-review.yaml), [mpdavis/homelab](https://github.com/mpdavis/homelab/blob/HEAD/.github/workflows/renovate-review.yml)). Untrusted input, a write token and secrets share one job.
- Claude emits a patch; a job with no token verifies it against the findings and an allowlist; a person approves; a separate job publishes it with a dedicated App. This is homeracker's design and GitHub Agentic Workflows' "safe outputs", where "the agent requests actions through structured output, and separate permission-controlled jobs execute permitted requests" ([gh-aw safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/)).
- Publishing with `GITHUB_TOKEN`, as fredrikmork/bike-condition does so that a malicious release cannot get its own checks green ([renovate-agent.yml](https://github.com/fredrikmork/bike-condition/blob/main/.github/workflows/renovate-agent.yml)). The pushed commit then starts no CI, and `GITHUB_TOKEN` cannot change workflow files, where most of this repository's fixes are.

## Decision

We will run Claude only in jobs whose tokens can read, and have a job that never runs Claude publish its patch after a job with no token verifies it and a person approves it, because, as homeracker found when it rejected letting its agent push or comment, that "puts a write credential next to fetched content" ([homeracker decision record](https://github.com/kellerlabs/homeracker/blob/main/docs/decisions/agent-adapts-scadfmt-to-openscad-nightly.md)), and the sources in Context rule out combining all three capabilities.

## Consequences

Autofix is four jobs (agent, verify, approve, publish) instead of one, with one approval click per fix. Each repository needs a verify allowlist and per-finding checks, kept current as its layout changes. The publishing App, `a-homelab-renovate-autofix`, has Contents and Workflows write and is installed on github-actions only to start, so its commit starts CI and can fix workflow inputs.

[Decision 0005](0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md) replaces "a person approves it" with approval only for patches that adopt a feature or could run code or reach secrets, plus threat detection on every patch. The rest of this decision stands.
