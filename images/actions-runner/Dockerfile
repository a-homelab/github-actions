# The runner image for the homelab's actions-runner-controller scale set
# (docs/actions-runner.md): GitHub's runner image plus the tools a-homelab
# workflows expect to find on ubuntu-latest. Docker itself runs in the pod's
# dind sidecar; this image only needs the CLI and its plugins.

FROM docker/compose-bin:v5.8.1@sha256:37ba7d58d1177e10aa5a1bd0053aab6b8c4e09f20f24f5f27b5684bd430164cb AS compose

# mikefarah's yq v4, which ubuntu-latest ships and workflows call as `yq`.
# Ubuntu's yq package is a different program with a different syntax.
FROM mikefarah/yq:4.55.1@sha256:fa87b3ad7c976c0bed64906caf15d7038da29b47d70259a613aa7694de6dc71b AS yq

# The tag is the runner version, which the image workflow also publishes as
# this image's tag. GitHub stops sending jobs to a runner 30 days after a
# newer release, and ARC 0.15 then switches the whole scale set off, so this
# line must keep moving.
FROM ghcr.io/actions/actions-runner:2.339.1@sha256:c42d2486c3e48af611257202bf1616cceaa916d5b56d5a1c84a5a138d206e84f

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

USER root

# gh comes from GitHub CLI's own apt repository, as its install guide
# describes; Ubuntu's package lags by many releases. Every package floats to
# the latest in its repository, and the weekly rebuild picks up new releases
# and security fixes.
# - build-essential, pkg-config, libssl-dev: Rust crates that compile C or
#   link OpenSSL (setup-rust, rust-* workflows).
# - python3-venv, python3-pip, pipx: actions/setup-python and our setup-python
#   action, whose Poetry path installs Poetry with pipx.
# - python-is-python3: `python`, which ubuntu-latest has and actions such as
#   re-actors/alls-green call.
# - zstd: actions/cache compresses with it when present and falls back to
#   slower gzip otherwise.
# - git-lfs: actions/checkout with lfs: true.
# - gnupg: codecov-action verifies its uploader's signature.
# hadolint ignore=DL3008
RUN install -d -m 0755 /etc/apt/keyrings \
    && curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        -o /etc/apt/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        > /etc/apt/sources.list.d/github-cli.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        file \
        gh \
        git-lfs \
        gnupg \
        libssl-dev \
        make \
        openssh-client \
        pipx \
        pkg-config \
        python-is-python3 \
        python3 \
        python3-pip \
        python3-venv \
        rsync \
        wget \
        xz-utils \
        zip \
        zstd \
    && rm -rf /var/lib/apt/lists/*

COPY --from=compose /docker-compose /usr/local/lib/docker/cli-plugins/docker-compose
COPY --from=yq /usr/bin/yq /usr/local/bin/yq

USER runner
