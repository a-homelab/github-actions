# Build and push container

Reusable workflow and composite action for building single- or multi-platform Docker images on GitHub-hosted runners and pushing them to ghcr, ECR, or both. The composite action is documented in [Composite actions](actions.md#build-push-container).

## Usage

A job that builds the repository's `Dockerfile` for amd64 and pushes it to ghcr:

```yaml
jobs:
  build:
    permissions:
      contents: read
      packages: write
      id-token: write
    uses: a-homelab/github-actions/.github/workflows/build-push-container.yaml@main
    with:
      service-name: example
```

The caller must grant all three permissions, even for a ghcr-only build; see [Registries and permissions](#registries-and-permissions).

## Architecture

The workflow builds each requested platform (amd64, arm64) in parallel on a native runner for that architecture, then merges the per-platform digests into the tagged image.

```
prepare -> build-push (matrix: one job per requested platform) -> merge
```

Every leg pushes its image by digest, untagged. `merge` creates the tags from the per-platform digests, for one platform or two. Nothing is visible under a tag until every leg has built and, when enabled, scanned.

`prepare` computes the tags, picks the build matrix, and generates the artifact suffix. The matrix is a table with one row per supported platform and the runner that builds it natively; `actions/filter-matrix` keeps the rows for the requested `platforms`. A mistyped platform fails there with a message naming it, instead of silently producing no job.

The image is never loaded into the runner's Docker engine. A load is a second, uncompressed copy of the image on the same disk, and scanning a loaded image makes Trivy export a third. On `ubuntu-latest` that is the difference between a large image building and not.

## Registries and permissions

`registries` takes `["ghcr"]` (the default), `["ecr"]`, or both. With ECR in the list, ECR is the canonical repository: each leg pushes its digest there, and `merge` copies the manifest to every tag in every registry.

The image path is `<registry>/<namespace>/<service-name>`. `image-namespace` defaults to the calling repository's owner; pass `/` for no namespace.

The workflow requests these permissions, and the caller must grant all of them, even for a ghcr-only build. An explicit `permissions:` block on the calling job is a ceiling, and GitHub rejects the call before anything runs if it is lower:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write   # GitHub OIDC -> AWS, used only for ECR
```

A ghcr package pushed this way is linked to the repository that pushed it and is private to it by default. Other repositories, and anything outside Actions, need access granted in the package's settings.

## Private repositories

`secrets.RELEASE_BOT_CLIENT_ID` and `secrets.RELEASE_BOT_PRIVATE_KEY` are optional. Supply them (usually with `secrets: inherit`) only when the checkout or the build needs a private repository the caller's `GITHUB_TOKEN` cannot read: a private submodule, or a Dockerfile that clones a sibling repository with the `github_token` build secret. Without them, `GITHUB_TOKEN` is used throughout.

## Runners

| Input | Default | Used for |
|-------|---------|----------|
| `runs-on` | the caller's `RUNS_ON` variable, else `ubuntu-latest` | tag computation, manifest merge |
| `runs-on-linux-amd64` | the caller's `RUNS_ON` variable, else `ubuntu-latest` | linux/amd64 build |
| `runs-on-linux-arm64` | `ubuntu-24.04-arm` | linux/arm64 build |

A private repository that sees the org's `RUNS_ON` variable builds amd64 on the homelab runners; see [Self-hosted runners](actions-runner.md).

arm64 builds must run on a native arm64 runner; there is no QEMU fallback, because emulated compiles are an order of magnitude slower and the failure mode is a timeout rather than an error.

## Caching

Off by default. `cache: true` exports the layer cache to the GitHub Actions cache with BuildKit's `type=gha` backend, `mode=max`, scoped per service and platform so the two matrix legs do not evict each other, and imports it on the next build.

It is opt-in because the Actions cache is 10 GB per repository with least-recently-used eviction, and a `mode=max` export carries every layer of the image including its base. A large image can never fit its own export and evicts everything else the repository caches on every run. A pull request's cache entries are only readable from that PR and from its base branch. `cache-from` and `cache-to` accept extra entries, one per line, for callers who want something else such as a registry cache.

`RUN --mount=type=cache` directories are not persisted between runs. BuildKit runs in a fresh container each time, so those mounts only help within a single build.

## Disk

`ubuntu-latest` has about 20 GB free. A build holds the checkout (twice over for Git LFS files: the object store and the working tree), the extracted image in the builder's store, and the compressed layers it pushes. An image whose extracted size approaches 15 GB fails during a `RUN` with `No space left on device`. The fix is a larger runner, passed as `runs-on-linux-amd64` or `runs-on-linux-arm64`.

## Scanning

`scan` is on by default. Trivy scans each platform's pushed image, by digest, from the registry, on the leg that pushed it. It is informational: findings go to the job summary and do not fail the build. `scan: false` turns it off.

The step sits before `merge` creates any tag. Making it a gate is a change to Trivy's `exit-code` in one place, and a failing leg then stops the tag from ever appearing. A validation build pushes nothing and has nothing to scan.

## Build secrets

`secrets.build-secrets` carries BuildKit secrets into the build, one `id=value` per line:

```yaml
jobs:
  build:
    uses: a-homelab/github-actions/.github/workflows/build-push-container.yaml@main
    with:
      service-name: my-service
    secrets:                 # GitHub's block for passing secrets to a called workflow
      build-secrets: |       # this workflow's list of BuildKit secrets
        api_key=${{ secrets.API_KEY }}
```

Each is available to `RUN --mount=type=secret,id=<id>` as `/run/secrets/<id>` for that step only; it enters neither a layer nor the cache, which a build-arg would. It is a `secrets:` input rather than a `with:` one because a caller's `with:` block cannot reference its own `secrets` context. Values are single lines: anything multi-line (a TOML or PEM file) goes across as base64 and is decoded inside the `RUN`.

The id `github_token` is reserved: the workflow always supplies it, as the release-bot App token when one is configured and the caller's `GITHUB_TOKEN` otherwise.

## Validation builds

`push: false` builds the image without a registry login and skips the digest export, the scan and the `merge` job. The result stays in the builder's cache and is discarded with the runner. Use a single platform for validation to avoid a wasted arm64 build.

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `service-name` | Canonical service name (required) | |
| `registries` | JSON list of registries, `ecr` and/or `ghcr` | `["ghcr"]` |
| `image-namespace` | Path segment between registry and service name; `/` for none | repository owner |
| `context` | Build context path | `.` |
| `file` | Dockerfile path | `./Dockerfile` |
| `build-args` | Docker build args | |
| `target` | Target stage | |
| `platforms` | JSON list of platforms | `["linux/amd64"]` |
| `push` | Push the built image | `true` |
| `tag-latest` | Tag and push latest | `true` |
| `tags` | Custom image tags, one per line | |
| `submodules` | Check out submodules | `false` |
| `lfs` | Download Git LFS files in the checkout | `false` |
| `cache` | Export and import the layer cache through the Actions cache | `false` |
| `cache-from` | Additional cache sources | |
| `cache-to` | Additional cache destinations | |
| `scan` | Trivy scan of each pushed platform image, by digest | `true` |
| `allow-fail` | Allow workflow to continue on failure | `false` |
| `runs-on` | Runner for utility jobs | `vars.RUNS_ON`, else `ubuntu-latest` |
| `runs-on-linux-amd64` | Runner for amd64 builds | `vars.RUNS_ON`, else `ubuntu-latest` |
| `runs-on-linux-arm64` | Runner for arm64 builds | `ubuntu-24.04-arm` |

| Secret | Description |
|--------|-------------|
| `RELEASE_BOT_CLIENT_ID` | Optional release-bot App client ID; see [Private repositories](#private-repositories) |
| `RELEASE_BOT_PRIVATE_KEY` | Optional release-bot App private key |
| `build-secrets` | BuildKit secrets, one `id=value` per line; see [Build secrets](#build-secrets) |

## Outputs

| Output | Description |
|--------|-------------|
| `registry` | Canonical registry host |
| `repository` | `<registry>/<namespace>/<service-name>` |
| `short-sha` | Short commit SHA usable as a rolling tag |
| `image-with-sha` | `<repository>:<ref>-<short-sha>` |
| `digest` | Digest of the last matrix leg's platform manifest |
| `image-ref` | `<repository>@<digest>` |

## Related topics

- [Composite actions](actions.md): `build-push-container`, `compute-image-tags`, `filter-matrix`, and `login-ecr`, which this workflow uses.
