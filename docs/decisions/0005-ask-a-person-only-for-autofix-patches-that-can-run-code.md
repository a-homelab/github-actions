---
status: accepted
date: 2026-12-03
---

# Ask a person only for autofix patches that can run code

## Context

[Decision 0002](0002-keep-write-tokens-out-of-the-job-that-runs-claude.md) had a person approve every [Renovate autofix](../design/0001-renovate-autofix.md) patch before it was committed. With automerge ([design 0002](../design/0002-renovate-automerge-and-feature-review.md)), Ben wants three cases: an update that needs no fix merges on its own; one whose fix is safe is fixed and merges on its own; and one whose fix needs him waits for his approval, then merges.

The risk the approval guarded against is prompt injection: text in release notes, which upstream maintainers or anyone who takes over their accounts can write, steering Claude into a harmful patch. A pushed commit runs the PR's workflows, from the PR's own files, with the repository's secrets, before anyone merges it.

How others handle an agent that writes to a PR branch:

- GitHub Agentic Workflows keeps the agent read-only and has separate jobs write its "safe outputs", restricted to allowed files, with `.github/` protected by default. Before any write, a threat-detection job, "automatically enabled" with safe outputs, checks the agent's output and patch for prompt injection, secret leaks and malicious patches. Manual approval is optional and implemented as a GitHub environment ([threat detection](https://github.github.com/gh-aw/reference/threat-detection/), [safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/), [triggers](https://github.github.com/gh-aw/reference/triggers/)).
- GitHub's Copilot coding agent pushes its work, but Actions don't run on its PRs until a person with write access clicks "Approve and run workflows", because workflows can be privileged and hold secrets ([reviewing Copilot PRs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/review-copilot-prs)).
- The design-patterns literature constrains an agent that has read untrusted input so the input can't trigger consequential actions, and reserves human approval for those actions ([Beurer-Kellner et al., 2025](https://arxiv.org/abs/2506.08837); [OWASP prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)).

## Options considered

- A person approves every patch (decision 0002 as written): the strongest gate, but a click for every rename a deprecation needs.
- No person: verify's rules and threat detection decide everything. A patch that adds a `run:` step or hands a secret to a new action would run in CI on push with no one looking.
- A person only for a patch that adopts a feature or changes a line that can run code or reach secrets, with threat detection on every patch.
- The same, but pushing first and waiting for the person's PR approval: one click at merge time, but the pushed patch would already have run in CI with secrets, which both GitHub products avoid.

## Decision

We will ask a person only for an autofix patch that adopts a feature or changes a line that can run code or reach secrets, and hold that patch in the `renovate-autofix-approval` environment until he approves it, because that follows GitHub's own agentic workflows: fixed rules and a threat-detection model on every write, and a person for the changes that can run code, before they run.

A line can run code or reach secrets when it sets `run`, `shell`, `uses`, `script`, `env`, `permissions`, `if`, `container`, `services`, `entrypoint`, `command` or `args`, or mentions `secrets.`, `github.token`, `GITHUB_TOKEN` or `github.event.`. A threat-detection job, Claude with only file-reading tools, checks every patch; a flag or a missing verdict stops it.

## Consequences

Most deprecation fixes, plain input and value renames, publish and automerge with no click. A feature adoption or a fix on a protected line waits for one click in the environment, after which the fixed commit is reviewed again and automerges on a pass. Threat detection costs a second, short Claude session per patch. The protected keys suit workflow files; repositories with other file types extend them when they adopt autofix. This replaces only decision 0002's "a person approves every patch"; its rule that Claude never holds a write token stands.

[Decision 0006](0006-approve-autofix-patches-with-a-comment-command.md) replaces the `renovate-autofix-approval` environment with a `/autofix apply` comment, because environment required reviewers aren't available in private repositories on our plan. The rest of this decision stands.
