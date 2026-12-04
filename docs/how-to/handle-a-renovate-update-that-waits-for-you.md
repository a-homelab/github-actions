# Handle a Renovate update that waits for you

Decide what happens to a Renovate PR the review didn't approve. The review labels these PRs `renovate-review/needs-review` and requests your review; its comment says why, and its last line says what it's waiting for.

## Prerequisites

- Write access to the repository.
- The repository runs the [Renovate review](../renovate-review.md). For automerge after your approval, it also has **Allow auto-merge** on and `automerge` in its `renovate.jsonc`.

## Read the review

Open the PR and read the review comment. It gives the verdict, a summary, and the findings grouped by kind, with each proposed change as a diff:

- **`review`**: the update is safe, or safe once a proposed fix is applied, but has something you should read, such as a new feature worth adopting or a deprecation.
- **`hold`**: the update isn't safe as it is: a breaking change needs work, or the review couldn't tell.
- **No verdict**: the review didn't finish, for example because the Claude subscription hit its usage limit. Re-run the failed workflow.

Then take one of the following actions.

## Apply a proposed fix

When autofix prepared a fix that needs you, a second comment shows the patch and the reasons it needs you. To commit it, reply to the PR with:

```
/autofix apply
```

Autofix reacts with eyes, commits the fix, and replies with the commit. The review runs again on the fixed commit, and the PR merges on its own if the review now passes. Case and extra spaces don't matter. To skip typing it, save it as a saved reply in your GitHub settings, and insert it with Ctrl+. (Cmd+. on a Mac).

If Renovate pushed to the PR after the fix was prepared, autofix replies that no fix is waiting for the current commit. The run for the new commit posts a new fix if one is needed.

## Merge the update as it is

To merge after reading the review, approve the PR. With auto-merge on, it merges once `Required checks passed` passes.

If the review is held and `enforce` is `true`, the `Required checks passed` check fails, so an approval isn't enough. To merge anyway, follow these steps:

1. Add the `renovate-review/override` label to the PR.
2. Re-run the failed workflow. The review reads the labels at run time, so the re-run passes without calling Claude.
3. Approve the PR.

## Rebuild or close the update

- To rebuild the branch from the current `main`, select the rebase checkbox in Renovate's PR comment. This drops any autofix commit, and the review and autofix run again on the rebuilt branch.
- To skip this update, close the PR. Renovate doesn't open it again for the same version.

## Related topics

- [Renovate review: Verdicts](../renovate-review.md#verdicts)
- [Renovate autofix: When a person approves](../renovate-autofix.md#when-a-person-approves)
- [Renovate architecture](../architecture/renovate.md)
