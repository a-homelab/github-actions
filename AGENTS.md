# AGENTS.md

Reusable GitHub workflows and composite actions that other a-homelab repositories call at `@main`, so a merged change reaches every caller on its next run. The [README](README.md) is the human entry point. Each reusable workflow has a reference page, `docs/<name>.md`, and the composite actions share `docs/actions.md`; how-to guides are in `docs/how-to/`, planned work in `docs/design/`, the decisions behind it in `docs/decisions/`, and dated research notes in `docs/research/`. Before changing any Renovate workflow, read [docs/architecture/renovate.md](docs/architecture/renovate.md): it shows how the Renovate run, review, and autofix fit together, and the invariants they keep.

## Commands

Run these on every workflow or action you change before handing over:

- Lint: `mise x actionlint@1.7.12 -- actionlint` (also runs shellcheck on `run:` scripts).
- Security: `GH_TOKEN=$(gh auth token -u benfuu) uvx zizmor@1 .github/workflows actions`. The older workflows carry 20 known findings; a change must not add any (compare the count before and after).
- Renovate config: `npx --yes --package renovate renovate-config-validator --strict` from the repository root.
- ASCII: `rg -n '[^\x00-\x7F]' .`; expect no output.

## Conventions

- Commit subjects follow Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor!:` with a `BREAKING CHANGE:` footer when a caller must change). Commit on `main`; Ben pushes.
- A change to a workflow's or action's inputs, outputs, secrets or permissions updates its reference page, and the README table when its purpose changes, in the same commit. Reference pages share one shape: Usage, Inputs, Secrets, Outputs, Permissions, How it works.
- Pin every third-party action by commit SHA with the version as a comment (`uses: owner/action@<sha> # v1.2.3`). Our own actions and workflows are referenced at `@main` and the shared Renovate preset leaves them alone.
- A reusable workflow's `workflow_call` inputs can't be enums; validate a string input that takes fixed values in the job's first step, as `renovate.yaml` does.
- A reusable workflow's job runs on `${{ vars.RUNS_ON || 'ubuntu-latest' }}`, or `${{ inputs.runs-on || vars.RUNS_ON || 'ubuntu-latest' }}` when it takes a `runs-on` input (default `""`), so private callers use the homelab runners and public ones stay on GitHub-hosted ([docs/actions-runner.md](docs/actions-runner.md)). Workflows that run only on this public repository keep `ubuntu-latest`. A step must not rely on a tool `ubuntu-latest` has and `images/actions-runner/Dockerfile` lacks; add it to the image or install it in the job.
- Authenticate GitHub Apps by client ID (`client-id:`), never `app-id:`, which create-github-app-token v3 deprecates.
- Pull request CI is `ci-pr.yaml`, workflow name `CI (PR)`; CI on pushes to `main` is `ci-main.yaml`, workflow name `CI (Main)`. `ci-pr.yaml` ends in the gate job `required-checks-passed`, named `Required checks passed` (re-actors/alls-green). The org ruleset `default` requires that exact name from GitHub Actions in every repository, so never rename it, and never give another job that name; a job that can be skipped goes in `allowed-skips`. A `ci-main.yaml` gate gets a different name, `Main checks passed`, which nothing requires ([decision 0008](docs/decisions/0008-name-the-required-check-required-checks-passed.md)).

## Gotchas

- The Renovate image is pinned as a literal `renovate-image: ghcr.io/renovatebot/renovate:<version>@sha256:<digest>`. `renovate-version` can't carry a digest, and an expression in either input stops Renovate updating it (docs/renovate.md, "Updating Renovate").
- `aquasecurity/trivy-action` lookups go through the `git-tags` datasource (`renovate.jsonc`): the aquasecurity org's IP allow list refuses GitHub API calls from runners.
- The Claude jobs in `renovate-review.yaml` hold a read-only token and never write; only the report job writes. Keep it that way (docs/decisions/0002-keep-write-tokens-out-of-the-job-that-runs-claude.md).
- `rg` skips `.github/` unless given `--hidden`.
- In zsh, `$var` holding several paths is one argument; pipe file lists through `xargs` instead of `cmd $files`.
- `gh` defaults to a work account; prefix a-homelab calls with `GH_TOKEN=$(gh auth token -u benfuu)`.

## Boundaries

- Never push, merge PRs, or change org settings (rulesets, secrets, Apps) without Ben asking.

## Contributing

- Use the `Assisted-by:` trailer from Ben's global policy; never `Co-Authored-By` or `Signed-off-by`.
- This repository is public. Commits, PRs, issues and comments carry no session history, discarded alternatives, links to private repositories' files, or names of private systems beyond what the docs already show.
