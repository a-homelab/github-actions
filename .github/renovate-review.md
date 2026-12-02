# Renovate review guide: a-homelab/github-actions

This repository holds reusable workflows and composite actions that other a-homelab repositories call at `@main`. A merged change reaches every caller on its next run, with no release in between.

What matters when an update lands here:

- **Action major versions.** A new major of an action used in `.github/workflows/` or `actions/*/action.yaml` can rename or remove inputs and outputs, change defaults, or need a newer runner. Check every place this repository passes inputs to the updated action, and every output it reads, against the new release notes.
- **Reusable workflow inputs.** If an updated action changes behaviour that a reusable workflow exposes to its callers (an input default, an output, a permission it needs), the callers in other repositories are affected too. Say so in the summary.
- **Permissions.** An action that needs a new `permissions:` scope fails at run time with a permission error. Flag any release note that mentions new permissions.
- **Renovate itself.** `RENOVATE_VERSION` in `.github/workflows/renovate.yaml` pins the Renovate image, and `renovatebot/github-action` runs it. A Renovate major can change config options; check the release notes for options the shared preset (a-homelab/renovate-config) or the workflow's environment variables use.
- **claude-code-action.** An update to `anthropics/claude-code-action` can change its inputs, outputs or security defaults (`allowed_bots`, `restrict_untrusted_prs`, `allow_fork_prs`). `.github/workflows/renovate-review.yaml` depends on `structured_output`, `claude_args` and `allowed_bots`.
- **npm packages in `actions/matrix-include`.** Development dependencies only affect building and testing that action. A major of `typescript`, `eslint` or `jest` usually needs config changes; flag it unless the PR shows the build still passes.
- **Digest pins.** An update that only moves a pinned commit SHA or image digest to the release it already names is low risk; check that the version comment and the SHA agree.
