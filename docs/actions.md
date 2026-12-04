# Composite actions

The composite actions in `actions/` are the steps a-homelab's reusable workflows are built from, and a job in any repository can run one as a step with `uses: a-homelab/github-actions/actions/<name>@main`. You'll usually reach the container actions through the `build-push-container.yaml` workflow ([Build and Push Container](build-push-container.md)) and the Rust actions through `rust-build.yaml` and `rust-build-test.yaml`, rather than calling them directly.

| Action | What it does | Used by |
| --- | --- | --- |
| [build-push-container](#build-push-container) | Builds one platform of a container image, pushes it by digest, and scans it with Trivy | `build-push-container.yaml` |
| [compute-image-tags](#compute-image-tags) | Computes the image names and tags for each registry | `build-push-container.yaml` |
| [filter-matrix](#filter-matrix) | Keeps the rows of a matrix `include` table whose key is in a list of values | `build-push-container.yaml` |
| [login-ecr](#login-ecr) | Assumes the AWS role through GitHub OIDC and logs in to ECR | `build-push-container.yaml`, and the `build-push-container` and `compute-image-tags` actions |
| [rust-build](#rust-build) | Runs `cargo build` | `rust-build.yaml`, `rust-build-test.yaml` |
| [rust-build-cross](#rust-build-cross) | Installs `cross` and runs `cross build` for one target | `rust-build.yaml` |
| [rust-format](#rust-format) | Runs `cargo fmt --all -- --check` | Callers |
| [rust-lint](#rust-lint) | Runs `cargo clippy -- -D warnings` | Callers |
| [rust-test](#rust-test) | Runs tests with `cargo-nextest` under `cargo-llvm-cov` and uploads coverage to Codecov | `rust-build-test.yaml` |
| [setup-python](#setup-python) | Installs Python, Poetry or uv, and optional apt packages | Callers |
| [setup-rust](#setup-rust) | Installs the stable Rust toolchain, sccache, the Rust cache, `cargo-binstall`, and optional GitHub App authentication for cargo | `rust-build.yaml`, `rust-build-test.yaml`, `rust-check.yaml`, `rust-lint.yaml` |
| [short-sha](#short-sha) | Outputs the first seven characters of the commit SHA | `short-sha.yaml`, and the `build-push-container` and `compute-image-tags` actions |

## build-push-container

Builds one platform of a container image with Docker Buildx and pushes it by digest, untagged, to the canonical repository: ECR when `ecr` is in `registries`, otherwise ghcr. The calling workflow runs it once per platform and creates the tags from the uploaded digests afterwards, as described in [Build and Push Container](build-push-container.md).

To build and push one platform after a checkout, add a step like this:

```yaml
- name: Build and push container
  uses: a-homelab/github-actions/actions/build-push-container@main
  with:
    service-name: my-service
    platforms: linux/amd64
    artifacts-suffix: abc1234
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `service-name` | Yes | | Canonical service name, unique across all services. The last path segment of the image. |
| `artifacts-suffix` | Yes | | Suffix for the digest artifact, which is named `digests-<platform>-<suffix>` with the platform's slashes replaced by dashes, for example `digests-linux-amd64-abc1234`. |
| `registries` | No | `["ghcr"]` | JSON list of registries: `ecr`, `ghcr`, or both. |
| `image-namespace` | No | `""` | Path segment between the registry host and the service name. Empty means the repository owner; `/` means no namespace. The action lowercases it. |
| `context` | No | `.` | Build context. |
| `file` | No | `./Dockerfile` | Path to the Dockerfile. |
| `build-args` | No | | Docker build arguments, passed to `docker/build-push-action`. |
| `target` | No | | Target stage. |
| `platforms` | No | `linux/amd64` | Target platform. One platform per run; the calling workflow runs a matrix. |
| `push` | No | `"true"` | Push the built image. `"false"` builds without a registry login, digest export, artifact upload, or scan, and the result stays in the builder's cache. |
| `cache` | No | `"false"` | Export the layer cache to the GitHub Actions cache (`type=gha`, `mode=max`, scoped per service and platform) and import it on the next build. |
| `cache-from` | No | | Additional cache sources, one per line. |
| `cache-to` | No | | Additional cache destinations, one per line. |
| `build-secrets` | No | | BuildKit secrets, one `id=value` per line, for `RUN --mount=type=secret,id=<id>`. Single-line values only; base64-encode anything multi-line. |
| `scan` | No | `"true"` | Run Trivy against the pushed image, by digest. Runs only when `push` is `"true"`. |
| `release-bot-github-client-id` | No | | GitHub App client ID. Set it only when the build must reach private repositories that `github-token` can't read. |
| `release-bot-github-app-private-key` | No | | GitHub App private key for `release-bot-github-client-id`. |
| `github-token` | No | `${{ github.token }}` | Token for the ghcr login and, without a release-bot App, the `github_token` build secret. |

| Output | Description |
| --- | --- |
| `registry` | Canonical registry host: the ECR registry, or `ghcr.io`. |
| `repository` | `<registry>/<namespace>/<service-name>`. |
| `short-sha` | Seven-character short SHA of the commit. |
| `image-with-sha` | `<repository>:<ref>-<short-sha>`, where `<ref>` is `GITHUB_REF_NAME` with every non-alphanumeric character replaced by `-`. The tag exists only once the calling workflow has created it. |
| `digest` | Digest of this platform's pushed manifest. |
| `image-ref` | `<repository>@<digest>`. |

The build secret `github_token` is always set: to the release-bot App token when `release-bot-github-client-id` is set, and to `github-token` otherwise.

The job needs `packages: write` to push to ghcr, and `id-token: write` when `registries` includes `ecr`, because the action runs [login-ecr](#login-ecr). Check out the repository before this step. The action never loads the image into the runner's Docker engine, and it writes the image, digest, platform, and Trivy results to the job summary. Trivy findings don't fail the step.

## compute-image-tags

Computes the full image names for each registry in `registries` and the tags to push them under.

To compute the tags for a ghcr image, add a step like this:

```yaml
- name: Compute tags
  id: tags
  uses: a-homelab/github-actions/actions/compute-image-tags@main
  with:
    service-name: my-service
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `service-name` | Yes | | Canonical service name, unique across all services. |
| `registries` | No | `["ghcr"]` | JSON list of registries: `ecr`, `ghcr`, or both. The action logs any other value as an invalid registry and skips it. |
| `image-namespace` | No | `""` | Path segment between the registry host and the service name. Empty means the repository owner; `/` means no namespace. The action lowercases it. |
| `tag-latest` | No | `"true"` | Add a `latest` tag. Applies only when `tags` is empty. |
| `tags` | No | | Custom tags, one per line. Replaces the default tags. The action strips a leading `v` from each one. |

| Output | Description |
| --- | --- |
| `images` | Image names, one per line: `<registry>/<namespace>/<service-name>` for each registry. |
| `tags` | Full image references with tags, one per line, for every image. |

Without `tags`, each image gets these tags, where `<ref>` is `GITHUB_REF_NAME` with every non-alphanumeric character replaced by `-`:

- `<ref>-<short-sha>`
- `<short-sha>`
- `pr-<number>-<short-sha>`, on `pull_request` events only.
- `latest`, when `tag-latest` is `"true"`.

The action logs in to ECR to learn the registry host when `registries` includes `ecr`, so the job then needs `id-token: write`. It uses `jq`, which GitHub-hosted runners provide.

## filter-matrix

Keeps the rows of a matrix `include` table whose `key` is one of `values`, and outputs the result for `strategy.matrix.include`. You write every combination a job supports as one row, with whatever that row needs (a runner label, an image, a version), and the caller's values select the rows. Rows keep the order of the table, not of `values`.

To pick the rows for the requested platforms, add a step like this:

```yaml
- name: Build matrix
  id: matrix
  uses: a-homelab/github-actions/actions/filter-matrix@main
  with:
    key: platform
    values: '["linux/arm64"]'
    include: |
      [
        {"platform": "linux/amd64", "runs-on": "ubuntu-latest"},
        {"platform": "linux/arm64", "runs-on": "ubuntu-24.04-arm"}
      ]
```

A later job uses the output like this:

```yaml
strategy:
  matrix:
    include: ${{ fromJson(needs.prepare.outputs.matrix-include) }}
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `include` | Yes | | JSON list of objects. The full table of combinations, each row a complete set of matrix keys. |
| `key` | Yes | | Field to filter on, for example `platform`. Every row must have it. |
| `values` | Yes | | JSON list of values to keep, for example `["linux/amd64"]`. |
| `strict` | No | `"true"` | Fail when a value in `values` matches no row. Must be `true` or `false`, because the action parses it as JSON. |

| Output | Description |
| --- | --- |
| `include` | Filtered JSON list, for `strategy.matrix.include`. |
| `count` | Number of rows kept. With `strict` off it can be `0`; gate the consuming job on it, because an empty `include` fails at strategy evaluation. |

The step fails when `include` or `values` isn't a JSON list, when a row lacks `key`, or, with `strict` on, when a value matches no row. The error names the unmatched values. `.github/workflows/test-filter-matrix.yaml` tests the action.

## login-ecr

Assumes an AWS IAM role through GitHub OIDC and logs Docker in to Amazon ECR.

To log in to ECR, add a step like this:

```yaml
- name: Login to ECR
  id: login-ecr
  uses: a-homelab/github-actions/actions/login-ecr@main
```

Inputs: none.

| Output | Description |
| --- | --- |
| `registry` | ECR registry host, from `aws-actions/amazon-ecr-login`. |

The job needs `id-token: write`. The role ARN, `arn:aws:iam::891612577002:role/github-oidc-provider-aws`, and the region, `us-east-2`, are fixed in `actions/login-ecr/action.yaml`, so the role's trust policy must allow the calling repository. The session lasts 3600 seconds.

## rust-build

Runs `cargo build` with the options you pass.

To build in release mode, add a step like this after [setup-rust](#setup-rust):

```yaml
- name: Build
  uses: a-homelab/github-actions/actions/rust-build@main
  with:
    options: --release
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `options` | No | | Arguments appended to `cargo build`. See the [`cargo build` options](https://doc.rust-lang.org/cargo/commands/cargo-build.html#options). |

Outputs: none.

The job needs a checkout and a Rust toolchain on the `PATH`; `rust-build.yaml` and `rust-build-test.yaml` run [setup-rust](#setup-rust) first.

## rust-build-cross

Installs [cross](https://github.com/cross-rs/cross) and runs `cross build` for one target.

To build for 64-bit ARM Linux, add a step like this after [setup-rust](#setup-rust):

```yaml
- name: Build
  uses: a-homelab/github-actions/actions/rust-build-cross@main
  with:
    target: aarch64-unknown-linux-gnu
    options: --release
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `target` | No | | Target triple. See [Platform support](https://doc.rust-lang.org/rustc/platform-support.html). The action marks it optional, but the command always passes `--target`, so you must set it. |
| `options` | No | | Arguments appended to `cross build`. See the [`cargo build` options](https://doc.rust-lang.org/cargo/commands/cargo-build.html#options). |

Outputs: none.

The action installs `cross` with `taiki-e/install-action`. The job needs a checkout and a Rust toolchain; `rust-build.yaml` runs one job per entry in its `targets` input, each after [setup-rust](#setup-rust).

## rust-format

Checks formatting with `cargo fmt --all -- --check` and fails when any file isn't formatted.

To check formatting, add a step like this after [setup-rust](#setup-rust):

```yaml
- name: Check formatting
  uses: a-homelab/github-actions/actions/rust-format@main
```

Inputs: none.

Outputs: none.

The job needs a checkout and a Rust toolchain with `rustfmt`. The `rust-lint.yaml` workflow runs the same command inline rather than through this action.

## rust-lint

Runs `cargo clippy -- -D warnings`, which fails on any Clippy warning.

To lint, add a step like this after [setup-rust](#setup-rust):

```yaml
- name: Lint
  uses: a-homelab/github-actions/actions/rust-lint@main
```

Inputs: none.

Outputs: none.

The job needs a checkout and a Rust toolchain with Clippy. The `rust-lint.yaml` workflow runs the same command inline rather than through this action.

## rust-test

Runs the workspace's tests with `cargo-nextest` and its doctests, both under `cargo-llvm-cov`, then uploads the coverage report to Codecov.

To run the tests and upload coverage, add a step like this after [setup-rust](#setup-rust):

```yaml
- name: Test
  uses: a-homelab/github-actions/actions/rust-test@main
  with:
    codecov-token: ${{ secrets.CODECOV_TOKEN }}
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `upload-coverage` | No | `"true"` | Upload coverage to Codecov. |
| `codecov-token` | No | | Codecov token. Required when `upload-coverage` is `"true"`. |
| `options` | No | | Arguments appended to `cargo llvm-cov ... nextest`. See [nextest options](https://nexte.st/docs/running/#options-and-arguments). |

Outputs: none.

The action runs these commands in order:

```sh
cargo llvm-cov --all-features --workspace --no-report nextest OPTIONS
cargo llvm-cov --no-report --doc
cargo llvm-cov report --doctests --codecov --output-path codecov.jso
```

`OPTIONS` is the value of the `options` input.

The action adds the `llvm-tools-preview` component with `rustup` and installs `cargo-llvm-cov` and `cargo-nextest` with `taiki-e/install-action`. The job needs a checkout and a Rust toolchain. The upload step fails the job on a Codecov error (`fail_ci_if_error: true`).

> **Note:** The report step writes `codecov.jso`, but the upload step passes `files: lcov.info`, which none of the action's steps create.

## setup-python

Installs Python with `actions/setup-python`, the Poetry or uv build tool, and any extra apt packages you name.

To set up Python with uv, add a step like this after the checkout:

```yaml
- name: Set up Python
  uses: a-homelab/github-actions/actions/setup-python@main
  with:
    tool: uv
    python-version-file: .python-version
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `tool` | No | `poetry` | Build tool: `poetry` or `uv`. |
| `python-version` | No | | Passed to `actions/setup-python` as `python-version`. |
| `python-version-file` | No | | Passed to `actions/setup-python` as `python-version-file`. |
| `system-dependencies` | No | | Space-separated apt packages, installed with `sudo apt-get install` after `apt-get update`. |

Outputs: none.

With `poetry`, the action installs Poetry with `pipx` and turns on `actions/setup-python`'s Poetry cache. With `uv`, it installs uv with `astral-sh/setup-uv` and turns on that action's cache. `system-dependencies` needs a runner with `apt-get` and passwordless `sudo`, such as a GitHub-hosted Ubuntu runner.

## setup-rust

Installs the stable Rust toolchain, sccache, `Swatinem/rust-cache`, and `cargo-binstall`, and optionally configures Git so cargo can fetch private GitHub dependencies with a GitHub App token.

To set up Rust with the default cache key, add a step like this after the checkout:

```yaml
- name: Setup rust
  uses: a-homelab/github-actions/actions/setup-rust@main
```

To let cargo fetch private dependencies from GitHub, pass a GitHub App like this:

```yaml
- name: Setup rust
  uses: a-homelab/github-actions/actions/setup-rust@main
  with:
    cargo-registry-use-custom-github-auth: "true"
    cargo-registry-github-client-id: ${{ secrets.CARGO_REGISTRY_GITHUB_CLIENT_ID }}
    cargo-registry-github-app-private-key: ${{ secrets.CARGO_REGISTRY_GITHUB_APP_PRIVATE_KEY }}
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `cache-shared-key` | No | | Passed to `Swatinem/rust-cache` as `shared-key`: a cache key used instead of the default job-based key. |
| `cache-key` | No | | Passed to `Swatinem/rust-cache` as `key`: a cache key appended to the default job-based key. |
| `cargo-registry-use-custom-github-auth` | No | `"false"` | Configure Git with a GitHub App token for `https://github.com/`. |
| `cargo-registry-github-client-id` | No | | GitHub App client ID for that token. |
| `cargo-registry-github-app-private-key` | No | | GitHub App private key for that token. |
| `cargo-registry-github-app-owner` | No | `${{ github.repository_owner }}` | Owner of the App installation the token is created for. |

Outputs: none.

With `cargo-registry-use-custom-github-auth` set to `"true"`, the action creates an App token, sets a global Git `http.https://github.com/.extraheader` with it, and sets `CARGO_NET_GIT_FETCH_WITH_CLI=true` for the rest of the job. The toolchain is always `stable`; `actions-rust-lang/setup-rust-toolchain` runs with its own cache off, and `Swatinem/rust-cache` caches instead. The action sets `SCCACHE_GHA_ENABLED` and `RUSTC_WRAPPER` only on the sccache install step, not in the job environment.

## short-sha

Outputs the first seven characters of `GITHUB_SHA`.

To get the short SHA, add a step like this:

```yaml
- name: Compute short SHA
  id: short-sha
  uses: a-homelab/github-actions/actions/short-sha@main
```

Inputs: none.

| Output | Description |
| --- | --- |
| `short-sha` | Seven-character short SHA of `GITHUB_SHA`. |

The `short-sha.yaml` reusable workflow wraps this action in a job for callers that need the value in a job output.
