# Self-hosted runners

Private a-homelab repositories run their CI on runners in the homelab Kubernetes cluster, so their jobs don't use the organization's included Actions minutes. Public repositories keep GitHub-hosted runners, which cost them nothing.

The runners come from an [actions-runner-controller](https://github.com/actions/actions-runner-controller) (ARC) runner scale set named `homelab-linux-x64`, deployed from a-homelab's gitops repository. This repository builds their image.

## How a job picks its runner

Every job in the reusable workflows runs on:

```yaml
runs-on: ${{ vars.RUNS_ON || 'ubuntu-latest' }}
```

Workflows with a `runs-on` input (`renovate.yaml`, `renovate-review.yaml`, `renovate-autofix.yaml`, `build-push-container.yaml`) use the input first when a caller passes one. A reusable workflow reads the calling repository's variables, so the caller decides where its jobs run.

The organization variable `RUNS_ON` holds `homelab-linux-x64` and is visible only to the private repositories selected for it. A repository that can't see it runs on `ubuntu-latest`. A repository that prefers to name its runner in its own workflows can pass `runs-on` instead of being selected.

> **Warning:** Never make `RUNS_ON` visible to a public repository. The runners' group refuses public repositories, so its jobs would wait for a runner until GitHub cancels them after 24 hours. A public repository also accepts pull requests from forks, and those must not run inside the homelab.

## Move a repository to the homelab runners

1. In the organization's **Settings**, go to **Secrets and variables** > **Actions** > **Variables**, edit `RUNS_ON`, and add the repository to its selected repositories.
2. In the repository's own workflows, replace each `runs-on: ubuntu-latest` with the expression from [How a job picks its runner](#how-a-job-picks-its-runner). Leave arm64 jobs on `ubuntu-24.04-arm`.
3. Remove any explicit `runs-on`, `runs-on-linux-amd64`, or `runs-on: ubuntu-latest` inputs the repository passes to the reusable workflows, unless the job needs a GitHub-hosted runner.
4. Check the job list in [What the runners provide](#what-the-runners-provide) against the workflows, and add a setup step for any tool they expect from `ubuntu-latest` that the image lacks.

## Move a repository back to GitHub-hosted runners

To move one repository back, for example while the cluster is down, create a repository variable `RUNS_ON` with the value `ubuntu-latest`. A repository variable overrides the organization variable of the same name. To move every repository, set the organization variable to `ubuntu-latest`.

Jobs already queued keep the label they were given. Cancel their runs and start new ones.

## What the runners provide

| | Homelab runner | `ubuntu-latest` |
| --- | --- | --- |
| Architecture | linux/amd64 only | amd64, and arm64 on `ubuntu-24.04-arm` |
| Lifetime | One job, then the pod and its volume are deleted | One job |
| Preinstalled tools | The image's list, in the following section | [The full runner image](https://github.com/actions/runner-images) |
| Docker | A `dockerd` sidecar in the same pod | The host's Docker |
| Docker Hub pulls | Anonymous from the home address, under Docker Hub's [pull limit](https://docs.docker.com/docker-hub/usage/pulls/) | Public images are usually exempt ([Actions limits](https://docs.github.com/en/actions/reference/limits)) |

### Image

`ghcr.io/a-homelab/actions-runner:<runner version>`, built from [`images/actions-runner/Dockerfile`](../images/actions-runner/Dockerfile). It is [GitHub's runner image](https://github.com/actions/runner/blob/main/images/Dockerfile) (Ubuntu 24.04 with git, curl, jq, unzip, sudo, the Docker CLI and buildx) plus:

- `gh`
- Docker Compose
- mikefarah's `yq` v4, the `yq` that `ubuntu-latest` ships
- `build-essential`, `pkg-config`, and `libssl-dev`, for Rust crates that compile C or link OpenSSL
- `libclang-dev`, for Rust crates that run bindgen at build time
- rustup with a minimal stable toolchain, in `~/.cargo` as on `ubuntu-latest`
- Python 3 with `pip`, `venv`, and `pipx`, also on the PATH as `python`
- `make`, `zstd`, `xz-utils`, `zip`, `rsync`, `wget`, `file`, `gnupg`, `openssh-client`, and `git-lfs`

Nothing else from `ubuntu-latest` is there: no Node.js, Go, Java, .NET, browsers, cloud CLIs, or tool cache. Install them with their setup actions or mise; each job downloads them again, because the runner starts empty.

### Docker

The runner container and `dockerd` share only the work directory, `/home/runner/_work`, and `/tmp`. A bind mount such as `docker run -v "$PWD:/repo"` works for paths under those two and for no others; `$HOME` isn't shared. Both containers share one network namespace, so a port that `docker run -p` or Docker Compose publishes is reachable from the job at `localhost`.

## Image updates

[`actions-runner-image.yaml`](../.github/workflows/actions-runner-image.yaml) builds the image on every pull request that changes it, and publishes it from `main` and every Monday, tagged with the runner version from the Dockerfile's `FROM` line. The weekly build republishes the same tag with current Ubuntu packages and `gh`. The gitops repository pins the tag and digest, and its Renovate moves both.

Renovate updates the `FROM` lines here. Keep the runner version moving: GitHub stops sending jobs to a runner that hasn't updated within 30 days of a newer release, or at once for a critical security release ([self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)), and ARC then switches the scale set off.
