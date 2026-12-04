---
status: accepted
date: 2026-12-04
---

# Name the required check "Required checks passed"

## Context

The org ruleset `default` requires one status check, from GitHub Actions, on every repository's default branch. It was the gate job named `CI` at the end of each `ci-pr.yaml`, which uses re-actors/alls-green to pass only when every other job passed or was allowed to skip.

- A ruleset matches a required check by its name, the job's `name:`, never by its workflow. Any job with that name in any workflow on the commit counts, so a generic name can be satisfied, or blocked, by an unrelated job. pre-commit-terraform adds a zero-width space to its gate's name on pushes to avoid exactly that collision ([ci-cd.yml](https://github.com/antonbabenko/pre-commit-terraform/blob/master/.github/workflows/ci-cd.yml)).
- Ben is standardizing CI files across repositories: `ci-pr.yaml` with workflow name `CI (PR)` and `ci-main.yaml` with `CI (Main)`. A workflow on pushes to `main` runs after the merge, so its gate can never be a required check, and its name must differ from the PR gate's.
- In 198 gate jobs that use alls-green, sampled from GitHub code search on 2026-12-04, `check` is the most common job id, about 40%, because the alls-green README uses it ([README](https://github.com/re-actors/alls-green#readme)). pydantic, setuptools and google/pprof use it. The rest are mostly descriptive: `all-green` (pyca/cryptography), `required-checks-passed` named "all required jobs passed" (astral-sh/uv), "CI succeeded" (teloxide), "All checks pass" (cookiecutter-pypackage). rust-lang/cargo's merge-queue gate, without alls-green, is `conclusion`. None used "gate" in the name.

## Options considered

- Keep `CI`: no ruleset change, but generic, and it reads `CI (PR) / CI` in the checks list.
- `check`, the most common name: the most likely to collide with an ordinary job.
- `Required checks passed`, as astral-sh/uv does: says what a green result means and can't be mistaken for an ordinary job. Needs the ruleset's required check changed when the repositories switch.

## Decision

We will name the gate job `required-checks-passed`, displayed as `Required checks passed`, in every `ci-pr.yaml`, and require that name in the org ruleset, because it states what passing means and no ordinary job will share it. A `ci-main.yaml` gate is named `Main checks passed`, and nothing requires it.

## Consequences

The ruleset's required check changes from `CI` to `Required checks passed` when github-actions and gitops push the rename; until both happen, an open PR waits on a check that never arrives. Every repository that adds `ci-pr.yaml` uses the same job, and no other job anywhere may take its name. Accepted decisions and designs written before this one still say `CI`; they describe the setup at the time.
