# Pull request check

Fails the check when a pull request's title or body doesn't match a regular expression. Use it to require Conventional Commits titles on pull requests, or to enforce your own title and body format.

## Usage

Call the workflow from a job that runs on pull request events, including `edited` so the check reruns when someone changes the title:

```yaml
name: PR

on:
  pull_request:
    types:
      - opened
      - edited
      - reopened
      - synchronize

jobs:
  pr-check:
    permissions: {}
    uses: a-homelab/github-actions/.github/workflows/pr-check.yaml@main
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `pr-title-regex` | No | A Conventional Commits title pattern, shown after this table | Regular expression the pull request title must match. |
| `pr-body-regex` | No | `.*` | Regular expression the pull request body must match. The default matches any body. |

The default `pr-title-regex` is the following:

```text
^(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test){1}(\([\w\-\.]+\))?(!)?: ([\s\S]*)
```

It accepts a title that starts with one of the listed types, an optional scope in parentheses, an optional `!`, then a colon, a space, and any description, for example `feat(api)!: drop the v1 endpoints`.

Both patterns are JavaScript regular expressions, compiled without flags and tested against the whole string. A pattern without `^` or `$` matches anywhere in the title or body.

## Secrets

None.

## Outputs

None.

## Permissions

The workflow declares no permissions, and the check makes no GitHub API calls: it reads the title and body from the event payload. The calling job needs no permissions.

## How it works

The workflow runs one job, `pr-title-check`, named `Check PR title and body`, on `ubuntu-latest`.

- Runs [agenthunt/conventional-commit-checker-action](https://github.com/agenthunt/conventional-commit-checker-action) with `pr-title-regex` and `pr-body-regex`.
- The action takes the title and body from the `pull_request` object of the event that started the calling workflow, so the calling workflow must run on a pull request event. On any other event the step fails.
- The action tests the title first, then the body. If either doesn't match, the step fails with a message that shows the text and the pattern it didn't match.
