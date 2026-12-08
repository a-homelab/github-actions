# Renovate architecture

This document is for people and agents changing a-homelab's Renovate automation. To set up a repository, see [renovate.md](../renovate.md), [renovate-review.md](../renovate-review.md) and [renovate-autofix.md](../renovate-autofix.md).

Renovate opens a pull request for each dependency update in an a-homelab repository. Claude reviews it, and a routine update with nothing to read merges on its own. An update that needs a migration gets a proposed fix, and anything a person should read waits for Ben. One rule shapes the whole structure: Claude only reads and proposes. Every write, from a comment to an approval to a commit, happens in a job that never runs Claude and decides with fixed rules ([decision 0002](../decisions/0002-keep-write-tokens-out-of-the-job-that-runs-claude.md)).

## System context

The following diagram shows the Renovate system, the person who works with it, and the systems it depends on:

```mermaid
---
title: System context diagram for a-homelab Renovate
---
flowchart TB
    accTitle: System context diagram for a-homelab Renovate
    accDescr: Ben reads and approves on GitHub; the Renovate system runs on GitHub, reads upstream releases, and sends review and fix sessions to Claude.

    ben["Ben<br/>[Person]<br/>Reads held updates, approves fixes"]
    system["a-homelab Renovate<br/>[Software System]<br/>Updates, reviews, fixes and merges dependencies"]
    github["GitHub<br/>[Software System, external]<br/>Repositories, Actions, ruleset, auto-merge"]
    upstream["Upstream projects<br/>[Software System, external]<br/>Releases, release notes, action.yml"]
    claude["Claude<br/>[Software System, external]<br/>Anthropic's model, through claude-code-action"]

    ben -->|"Reads reviews, approves PRs,<br/>replies /autofix apply in<br/>[GitHub web UI]"| github
    github -->|"Starts workflows in<br/>[Actions events]"| system
    system -->|"Opens PRs, comments,<br/>approves and commits through<br/>[GitHub API]"| github
    system -->|"Looks up versions and<br/>reads release notes from<br/>[HTTPS]"| upstream
    system -->|"Runs review, fix and<br/>threat-detection sessions on<br/>[HTTPS]"| claude
```

Key: each box names its C4 type in brackets. Every arrow points from the element that acts.

The diagram shows these relationships:

- Ben reads reviews, approves pull requests, and replies `/autofix apply`, all in GitHub's web UI.
- GitHub starts the system's workflows on schedules, pull request events, and comments. The system runs entirely on GitHub Actions.
- The system opens pull requests, comments, approves, and commits through the GitHub API.
- The system looks up versions and reads release notes from upstream projects.
- The system runs Claude sessions for review, fixing, and threat detection.

## Containers

The following diagram shows the workflows and configuration inside the system, and how they call each other:

```mermaid
---
title: Container diagram for a-homelab Renovate
---
flowchart LR
    accTitle: Container diagram for a-homelab Renovate
    accDescr: The Renovate run reads the preset and opens PRs; GitHub starts the CI and command callers, which call the review and autofix workflows; those use Claude and write back to GitHub.

    subgraph sys ["a-homelab Renovate [Software System]"]
        preset["Shared preset<br/>[Container: JSONC]<br/>Update rules"]
        run["Renovate run<br/>[Container: renovate.yaml]<br/>Opens and updates PRs"]
        ci["CI caller<br/>[Container: ci-pr.yaml]<br/>Runs review and autofix"]
        cmd["Command caller<br/>[Container: renovate-autofix-<br/>command.yaml]<br/>Runs /autofix apply"]
        review["Review<br/>[Container: renovate-review.yaml]<br/>Verdict, approval, comment"]
        autofix["Autofix<br/>[Container: renovate-autofix.yaml]<br/>Patch, verify, publish"]
    end

    github["GitHub<br/>[Software System, external]<br/>PRs, ruleset, auto-merge"]
    claude["Claude<br/>[Software System, external]"]

    run -->|"Extends<br/>[local> preset]"| preset
    run -->|"Opens PRs<br/>[GitHub API]"| github
    github -->|"Starts<br/>[pull_request]"| ci
    github -->|"Starts<br/>[issue_comment]"| cmd
    ci -->|"Calls<br/>[workflow_call]"| review
    ci -->|"Calls if fixable<br/>[workflow_call]"| autofix
    cmd -->|"Calls<br/>[workflow_call]"| autofix
    review -->|"Comments, approves<br/>[GitHub API]"| github
    autofix -->|"Commits fixes<br/>[GraphQL]"| github
    review -->|"Assesses with<br/>[claude-code-action]"| claude
    autofix -->|"Patches with<br/>[claude-code-action]"| claude
```

Key: each box names its C4 type in brackets, and each container its file. Every arrow points from the element that acts. `workflow_call` is a reusable workflow call within one Actions run.

The diagram shows these relationships:

- The Renovate run extends the shared preset and opens pull requests and commits as the `a-homelab-renovate` App.
- GitHub starts the CI caller on pull request events and the command caller on new comments.
- The CI caller calls the review, and calls autofix when the review reports at least one fixable finding.
- The command caller calls autofix to commit a fix someone approved with a comment.
- The review and autofix run Claude through `anthropics/claude-code-action`.
- The review comments, labels, and approves as the `a-homelab-renovate-review` App. Autofix commits as the `a-homelab-renovate-autofix` App.

The containers live in two repositories:

| Container | Where | Runs |
| --- | --- | --- |
| Shared preset | `default.jsonc` in a-homelab/renovate-config | Read by every Renovate run |
| Renovate run | `renovate.yaml` here, called by each repository's own `renovate.yaml` (`run-renovate.yaml` in this repository, beside the reusable one) | Hourly at minute 17, on a `renovate.jsonc` change, on a ticked dashboard or PR checkbox, and by hand |
| CI caller | `ci-pr.yaml` in each repository | On pull requests to `main`: opened, synchronized, reopened |
| Review | `renovate-review.yaml` here | Called by the CI caller |
| Autofix | `renovate-autofix.yaml` here | Called by the CI caller and the command caller |
| Command caller | `renovate-autofix-command.yaml` in each repository | On new comments, from the default branch |

Callers reference the reusable workflows at `@main`, so a change merged here reaches every repository on its next run.

## Identities and permissions

Each identity can do only what its job needs, and only jobs that never run Claude hold one that can write.

| Identity | Permissions | Held by | Does |
| --- | --- | --- | --- |
| `a-homelab-renovate` App | Set on the App | The Renovate run | Opens, updates, and merges Renovate PRs; GitHub's auto-merge merges as this App |
| `a-homelab-renovate-review` App | Contents write, Pull requests write | The review's `report` job, with a token limited to Pull requests write | Approves a clean pass and withdraws approvals |
| `a-homelab-renovate-autofix` App | Contents write, Workflows write | Autofix's `publish` job | Commits an approved or safe fix |
| `GITHUB_TOKEN` | Read in every job that runs Claude; Pull requests write in `report`, `request`, `command` and `publish` | Each job | Reads PRs; posts comments, labels, and review requests |
| `CLAUDE_CODE_OAUTH_TOKEN` | A Claude subscription token | The `assess`, `agent` and `detect` jobs | Runs Claude sessions |

The review App needs Contents write because an App's approval doesn't count toward a required review without it, as community testing found ([design 0002](../design/0002-renovate-automerge-and-feature-review.md#updates)). The `report` job's token asks only for Pull requests write, and the first automerge, PR #7, showed that approval counts.

The org ruleset `default` decides when anything can merge into a default branch: one approving review, the `Required checks passed` check, squash merges only, and a linear history. Approvals stay valid after new pushes, and branches don't have to be up to date. Organization admins can bypass it.

## Lifecycle of an update

The following diagram shows a routine update, from Renovate opening the pull request to GitHub merging it:

```mermaid
sequenceDiagram
    accTitle: Lifecycle of a routine Renovate update
    accDescr: Renovate opens a PR with auto-merge on, CI calls the review, Claude passes it, the review App approves, and GitHub merges once CI passes.
    autonumber
    participant R as Renovate run
    participant GH as GitHub
    participant CI as CI caller
    participant RV as Review

    R->>GH: Open the PR, turn on auto-merge
    GH->>CI: pull_request opened
    CI->>RV: Call renovate-review.yaml
    Note over RV: Claude assesses the diff,<br/>read-only: pass, no findings
    RV->>GH: Approve as the review App
    RV->>GH: Post the review comment
    CI->>GH: CI check passes
    Note over GH: Auto-merge squash-merges
    R->>GH: Next run updates the dashboard
```

1. The Renovate run pushes a `renovate/` branch, opens the pull request, and turns on GitHub's auto-merge, because `renovate.jsonc` sets `automerge`.
2. GitHub starts the CI caller for the opened pull request.
3. The CI caller calls the review. Its `assess` job asks Claude to review the diff, the notes of every release the update spans, and how the repository uses each dependency. Claude can only read, and returns a `pass` verdict with no findings.
4. The `report` job approves the pull request as the review App.
5. The `report` job posts or updates the review comment.
6. The `Required checks passed` gate job passes, because the review passed. With one approval and a passing `Required checks passed` check, the ruleset is satisfied, and auto-merge squash-merges the pull request as the Renovate App.
7. Renovate's next scheduled run updates the Dependency Dashboard. Renovate doesn't run on merges.

Renovate opens a branch only for releases at least 3 days old (`minimumReleaseAge` with `internalChecksFilter: strict`). A release without a timestamp counts as old enough (`minimumReleaseAgeBehaviour: timestamp-optional`). These settings live in this repository's `renovate.jsonc`, not the shared preset, until other repositories run the review.

## How the review decides

The review runs three jobs: `context`, `assess`, and `report`. The following diagram shows how they turn a pull request event into a verdict, an approval, and a check result:

```mermaid
flowchart TB
    accTitle: How the Renovate review decides
    accDescr: The context job reuses or skips; Claude assesses; the report job applies fixed rules, then approves or withdraws, flags for a person, and passes or fails the check.

    event["PR opened, synchronized or reopened"]
    override{"Override label<br/>on the PR?"}
    same{"Same diff as the<br/>last pass?"}
    assess["assess: Claude reviews,<br/>read-only"]
    got{"Verdict<br/>returned?"}
    rules["report: check each finding's fix;<br/>pass with any non-security finding<br/>becomes review"]
    verdict{"Verdict"}
    approve["Approve as the review App"]
    withdraw["Withdraw the App's approval<br/>and approvals of older commits;<br/>label and request a review"]
    enforce{"enforce: true and<br/>hold or missing?"}
    fail["Check fails"]
    pass["Check passes"]
    nochange["Check passes;<br/>approvals untouched"]

    event --> override
    override -->|"yes"| nochange
    override -->|"no"| same
    same -->|"yes: reused"| approve
    same -->|"no"| assess
    assess --> got
    got -->|"no: missing"| withdraw
    got -->|"yes"| rules
    rules --> verdict
    verdict -->|"pass"| approve
    verdict -->|"review or hold"| withdraw
    approve --> pass
    withdraw --> enforce
    enforce -->|"yes"| fail
    enforce -->|"no"| pass
```

The diagram shows these rules:

- The `context` job fingerprints the diff with `git patch-id`. With the override label (`renovate-review/override`), the check passes without Claude, and nothing is approved or withdrawn. When the diff matches the last `pass`, which happens when Renovate rebases without changing anything, the review reuses it and keeps the approval.
- Otherwise the `assess` job runs Claude on the base commit, with the PR's changes read through `gh pr diff`. Claude returns a JSON verdict: `verdict`, `risk`, `summary`, `updates`, `findings`, and `actions_required`.
- The `report` job's first step, `Check the findings`, applies fixed rules. A finding stays `fix: auto` only with every field a fix needs, `high` confidence, a source on github.com or raw.githubusercontent.com, and a file matching `fixable-paths`. A `pass` with any finding other than a `security` fix becomes `review`. The step numbers the findings `f1`, `f2`, and so on.
- On a `pass`, the review App approves. On `review`, `hold`, or a missing verdict, it withdraws its own approval and any approval of an earlier commit, a person's included, because the ruleset keeps approvals across pushes. Then the PR gets the `renovate-review/needs-review` label and a review request to `reviewers`, once, when the label is first added.
- With `enforce: true`, a `hold` or a missing verdict fails the check. A `review` never fails it; the missing approval is what holds the merge.

The review's comment groups findings by kind (breaking changes, security fixes, deprecations, features worth adopting, changed defaults, behaviour changes, other) and shows each replacement as a diff. Its last line says what happens next, such as "Approved for automerge." or "Waiting for a person's approval.".

The review's outputs feed autofix: `fixable-count`, the checked `findings`, and `automerge`.

## How autofix decides

Autofix turns `fix: auto` findings into one commit on the Renovate branch ([decision 0001](../decisions/0001-land-renovate-fixes-on-the-renovate-pr.md)). The following diagram shows its jobs and the three ways a run ends: published, waiting for a person, or stopped:

```mermaid
flowchart TB
    accTitle: How Renovate autofix decides
    accDescr: Context gates the run, Claude writes a patch, verify and threat detection check it, and the patch publishes at once or waits for /autofix apply.

    start["Review reports fixable-count > 0"]
    ctx{"context: only Renovate's<br/>commits, and auto findings<br/>in fixable-paths?"}
    skip["Skipped"]
    agent["agent: Claude edits pr-head/<br/>with a read-only token"]
    verify{"verify: allowed files and<br/>lines, no pins, applies,<br/>verify-run passes?"}
    detect{"detect: no prompt injection,<br/>secret leak or<br/>malicious change?"}
    stop["Stopped: nothing committed"]
    need{"Adopts a feature, or changes<br/>a line that can run code<br/>or reach secrets?"}
    request["request: store the patch,<br/>comment it on the PR"]
    cmd{"/autofix apply from someone<br/>with write access, for the<br/>PR's current commit?"}
    reply["Reply says why;<br/>nothing committed"]
    publish["publish: one signed commit<br/>as the autofix App"]
    again["New CI run reviews<br/>the fixed commit"]

    start --> ctx
    ctx -->|"no"| skip
    ctx -->|"yes"| agent
    agent --> verify
    verify -->|"no"| stop
    verify -->|"yes"| detect
    detect -->|"no"| stop
    detect -->|"yes"| need
    need -->|"no"| publish
    need -->|"yes"| request
    request --> cmd
    cmd -->|"no"| reply
    cmd -->|"yes"| publish
    publish --> again
```

The diagram shows these steps:

- `context` skips the run when the branch has a commit by anyone other than `a-homelab-renovate[bot]`, such as an earlier autofix commit or a person's. This is the loop guard. It also keeps only `auto` findings inside `fixable-paths`.
- `agent` checks out the base commit at the workspace root and the PR head in `pr-head/`. It moves the head's git directory out of Claude's reach, so Claude can't plant git config, and lets Claude edit only under `pr-head/`. Claude re-reads each finding's source, applies the replacements, and reports what it applied and skipped. The job uploads the diff as `renovate-autofix-patch`.
- `verify` holds no token. It accepts only plain edits of existing files that match `fixable-paths`, where every removed or added line belongs to a finding's `current` or `replacement`. It refuses Renovate's config, the review and autofix wiring, agent config, and any version pin. Then it applies the patch to the PR head, runs the caller's `verify-run` commands, and uploads `renovate-autofix-verified`.
- `detect` is threat detection, modelled on GitHub Agentic Workflows: a second Claude session that never saw the release notes, with tools that can only read files. Any flag, or no verdict, stops the run.
- `verify` also decides whether a person must approve: a `feature` finding, or a changed line with a key such as `run`, `uses`, `env` or `permissions`, or mentioning `secrets.`, `github.token` or `github.event.` ([decision 0005](../decisions/0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md)).
- When no person is needed, `publish` commits right away. Otherwise `request` stores the patch as `renovate-autofix-pending` and posts it on the PR, asking for `/autofix apply`.
- `publish` commits through GraphQL `createCommitOnBranch` with `expectedHeadOid`, so the commit fails if the branch moved. GitHub signs it and names the App as author, and because an App made it, CI runs again on the fixed commit.

## Approving a fix with a comment

A fix that needs a person waits, stored as an artifact and on no branch, until someone replies to its comment ([decision 0006](../decisions/0006-approve-autofix-patches-with-a-comment-command.md)). The following diagram shows that path:

```mermaid
sequenceDiagram
    accTitle: Approving an autofix patch with /autofix apply
    accDescr: Ben replies /autofix apply; autofix checks access and finds the stored patch for the current commit, then commits it and replies.
    autonumber
    actor B as Ben
    participant GH as GitHub
    participant AF as Autofix
    participant CC as Command caller

    B->>GH: Reply "/autofix apply"
    GH->>CC: issue_comment from a member
    CC->>AF: Call renovate-autofix.yaml
    AF->>GH: React, check access and PR
    AF->>GH: Find the stored patch for the head
    alt No patch for the current commit
        AF->>GH: Reply that no fix is waiting
    else Stored patch found
        AF->>GH: Commit it as the autofix App
        AF->>GH: Reply with the commit
        Note over GH: New CI run reviews the fix
    end
```

1. Ben replies `/autofix apply` to the comment that shows the patch.
2. GitHub starts the command caller. Its filter only lets through a comment that starts with `/autofix`, on a pull request, from an owner, member, or collaborator, so strangers' comments never start a runner.
3. The command caller calls autofix, which runs only its `command` and `publish` jobs.
4. The `command` job matches the first line, ignoring case and extra spaces, and replies with the right command to anything else starting with `/autofix`. It reacts with eyes, then confirms through the API that the commenter has write access and that the PR is an open Renovate PR.
5. It looks for a `renovate-autofix-pending` artifact made for the PR's current head commit.
6. If there's none, because Renovate or anyone else pushed since, it replies that no fix is waiting, and nothing is committed.
7. Otherwise `publish` commits that stored patch as the autofix App, refused if the branch moved since.
8. `publish` replies with the commit link. The commit starts a new CI run, and the review checks the fixed commit.

GitHub runs `issue_comment` workflows from the default branch, so a pull request can't change the checks in this path.

## States of a Renovate pull request

The following diagram shows the states a Renovate pull request moves through:

```mermaid
stateDiagram-v2
    accTitle: States of a Renovate pull request
    accDescr: A PR is reviewed after every new commit; a pass is approved and merges; other verdicts wait for a person or for /autofix apply.
    state "Being reviewed" as Reviewing
    state "Approved for automerge" as Approved
    state "Waiting for a person" as Waiting
    state "Fix waiting for /autofix apply" as FixWaiting

    [*] --> Reviewing: Renovate opens the PR
    Reviewing --> Approved: pass
    Reviewing --> Waiting: review, hold or no verdict
    Reviewing --> FixWaiting: fix needs a person
    Reviewing --> Reviewing: fix published
    Approved --> Merged: CI passes
    Waiting --> Merged: a person approves
    FixWaiting --> Reviewing: /autofix apply
    Approved --> Reviewing: new commit
    Waiting --> Reviewing: new commit
    FixWaiting --> Reviewing: new commit
    Merged --> [*]
```

The diagram shows these transitions:

- Every push to the branch, by Renovate or by autofix, starts a new review.
- A `pass` is approved and merges once CI passes. A push before then starts a new review, and the approval is withdrawn if the new commit doesn't qualify.
- A `review`, `hold`, or missing verdict waits for a person. Approving the current commit merges it, because auto-merge is already on.
- A fix that needs a person waits for `/autofix apply`. A push to the branch first makes the stored fix stale.
- A fix that needs no person publishes at once, and the fixed commit is reviewed again.
- Once autofix or a person commits, Renovate stops updating the branch, so the PR keeps its fix until it merges or closes ([decision 0003](../decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md)).

## Edge cases

| Case | What happens | Where |
| --- | --- | --- |
| Renovate rebases without changing the diff | The review reuses the earlier `pass` and keeps the approval; no Claude session | review `context` |
| Renovate pushes a different change to an approved PR | The new run withdraws the App's approval, and a person's approval of the older commit, unless the new commit passes | review `report` |
| The review returns no verdict (usage limit, expired token) | Treated as a hold: approvals withdrawn, PR flagged; the check fails only with `enforce: true` | review `report` |
| Withdrawing an approval fails | The `report` job fails, so `Required checks passed` fails and nothing merges | review `report` |
| Ben adds `renovate-review/override` | The check passes without Claude; nothing is approved or withdrawn, so Ben approves to merge | review `context` |
| Claude says `pass` but lists a deprecation | The verdict becomes `review` | review `report` |
| The release-age wait drops updates from a grouped branch | The commit carries only the old-enough updates, but the PR description can still list all of them (PR #7); the review reads the diff, not the description | Renovate |
| A person or autofix has committed to the branch | Renovate stops updating it; autofix doesn't run again on it | Renovate, autofix `context` |
| Ben ticks Renovate's rebase checkbox on a fixed PR | Renovate rebuilds the branch without the fix; the review and autofix run again | Renovate |
| Claude's patch changes a line no finding names | `verify` fails; nothing is committed | autofix `verify` |
| Threat detection flags the patch or returns nothing | `detect` fails; nothing is committed | autofix `detect` |
| Renovate pushes while a fix waits for `/autofix apply` | The command finds no stored patch for the new commit and says so; the new run can store a new fix | autofix `command` |
| The branch moves between `verify` and `publish` | `createCommitOnBranch` refuses the commit because of `expectedHeadOid` | autofix `publish` |
| Someone without write access comments `/autofix apply` | A member or collaborator without write access gets a reply; anyone else never starts a runner | command caller, autofix `command` |
| A new push arrives while Claude is still working | The newer run cancels the older `assess` or `agent` job for that PR | concurrency groups |
| A held update is fine as it is | A person approves the PR; auto-merge merges it once `Required checks passed` passes | GitHub |

## Invariants

- No job that runs Claude (`assess`, `agent`, `detect`) holds a token that can write, and Claude has no shell beyond read-only `gh` commands.
- Only fixed rules approve or commit. Claude's `fix: auto` and `pass` are proposals that the `report` and `verify` steps check.
- Nothing from a patch that needs a person reaches a branch, so nothing from it runs in CI, before someone with write access approves it.
- The `Required checks passed` gate never waits for autofix, so a fix waiting for approval never holds the required check open.
- Autofix never changes Renovate's config, the review and autofix wiring, agent config, or a version pin.
- A repository without the review App never gets an approval from it, so its Renovate PRs never automerge.
- A repository whose `renovate.jsonc` doesn't set `automerge` never has GitHub's auto-merge turned on, so an approval alone merges nothing.

## Rollout

github-actions, gitops and helm-charts run the full system. In gitops a merge deploys, so its `renovate.jsonc` turns automerge off for the updates that could take the cluster down: Cilium, and minor or major updates of Istio, the GPU Operator, Rook and Ceph. Ben merges those. Its CI renders each affected Argo CD Application before and after the change, with the diff of each upstream chart's default values, for the review to read as `rendered-diff-artifact`. Autofix's `verify-run` renders the patched values again and validates them against the Kubernetes and CRD schemas. Its `protected-pattern` sends patches that change privilege-granting Helm values keys to a person.

In helm-charts a merge deploys too, because gitops deploys most of its charts from `HEAD`. Its `renovate.jsonc` holds `common` library updates and majors for Ben, and types chart updates `fix` so release tooling can release them. Its CI renders each chart a PR touches before and after the change, with each values file in its `ci/` and `examples/` directories or its defaults, checks the renders with kubeconform, pluto and kube-linter, and passes the result as `rendered-diff-artifact`; autofix's `verify-run` renders the patched charts again and fails on an error the patch introduces. Renovate logs in to its private chart registry through the `host-rules` secret.

Adding a repository means its own `ci-pr.yaml`, `renovate-autofix-command.yaml`, review guide, `fixable-paths` and `verify-run`, and access to the org variables and secrets. Automerge also needs the automerge settings in its `renovate.jsonc`. Once every repository automerges, the automerge and release-age settings move to the shared preset.

## Testing

Run actionlint, zizmor, the Renovate config validator, and the ASCII check from `AGENTS.md` on every change. A job's shell runs locally: extract its `run` script with PyYAML, put a stub `gh` first on `PATH` that logs its arguments, and run it under `env -i` with the step's environment. The Claude steps run only on a real Renovate pull request.

## Decisions

The reasons behind this structure are in `docs/decisions/` and `docs/design/`:

- [Design 0001: Renovate autofix](../design/0001-renovate-autofix.md) and [design 0002: automerge and feature review](../design/0002-renovate-automerge-and-feature-review.md).
- [0001: land fixes on the Renovate PR](../decisions/0001-land-renovate-fixes-on-the-renovate-pr.md).
- [0002: keep write tokens out of the job that runs Claude](../decisions/0002-keep-write-tokens-out-of-the-job-that-runs-claude.md).
- [0003: keep autofix out of `gitIgnoredAuthors`](../decisions/0003-keep-renovate-autofix-out-of-gitignoredauthors.md).
- [0004: automerge through an approver App](../decisions/0004-automerge-renovate-prs-through-an-approver-app.md).
- [0005: ask a person only for patches that can run code](../decisions/0005-ask-a-person-only-for-autofix-patches-that-can-run-code.md).
- [0006: approve patches with a comment command](../decisions/0006-approve-autofix-patches-with-a-comment-command.md).
- [0007: review updates exhaustively and adopt features eagerly](../decisions/0007-review-updates-exhaustively-and-adopt-features-eagerly.md).
- [0008: name the required check "Required checks passed"](../decisions/0008-name-the-required-check-required-checks-passed.md).
