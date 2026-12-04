# Short SHA

Returns the first 7 characters of the commit SHA that started the calling workflow, for use as an image tag or version suffix in later jobs. The [short-sha](actions.md#short-sha) composite action does the same within a job, without a job of its own.

## Usage

Call the workflow from a job, and read its output from a later job through `needs`:

```yaml
jobs:
  short-sha:
    permissions: {}
    uses: a-homelab/github-actions/.github/workflows/short-sha.yaml@main

  build:
    needs: short-sha
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building ${SHORT_SHA}"
        env:
          SHORT_SHA: ${{ needs.short-sha.outputs.short-sha }}
```

## Inputs

None.

## Secrets

None.

## Outputs

| Output | Description |
| --- | --- |
| `short-sha` | The first 7 characters of `GITHUB_SHA`. |

`GITHUB_SHA` is the commit of the event that started the calling workflow. On a `pull_request` event, it's the merge commit GitHub creates for the pull request, not the head commit of the pull request branch.

## Permissions

The workflow declares no permissions and uses no token. The calling job needs no permissions.

## How it works

The workflow runs one job, `get-short-sha`, named `Get short SHA`, on `ubuntu-latest`.

- Runs the [short-sha](actions.md#short-sha) composite action at `@main`, which cuts `GITHUB_SHA` to 7 characters.
- Passes the action's `short-sha` output out as the workflow's `short-sha` output.
