FROM registry.gitlab.com/gitlab-org/cli:v1.140.0@sha256:564fdf43551311f571a7d1b6262d2eeb26c4a6c17c8ae0ce2f5417a8d3bdfa57 AS glab
FROM ghcr.io/getpaseo/paseo:0.22.1@sha256:e5ccaff8580d48eb53693537f503713ca0cbeb91bf294a301de4fe4c7e613d48 AS base

FROM base AS tools
USER 1000:1000
ARG TARGETARCH
ARG GH_VERSION=2.105.0
ARG KETCH_VERSION=0.21.1
ARG MISE_VERSION=2026.12.15
RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) ketch_arch=x86_64; mise_arch=x64; \
        mise_sha=9dc994017cf6af3c8f73cd9ab06539bc76282561259d6b34af4577e36a08eaec; \
        ketch_sha=d7e8c02ec8bc41b93060b73a7ced773d9f5921472f4faca8eba9985fc898ca48; \
        gh_sha=79e7ab5db738c48777b696e374f8b428f0647debfb424f44d2f426370407fe2f ;; \
      arm64) ketch_arch=arm64; mise_arch=arm64; \
        mise_sha=325f3dc74db7a37945af0468d0a37b08af5fa30f29c81b765c53e1d4e812488b; \
        ketch_sha=a5b3bf2c654305f250e6b9b7447be15b294f4d2aed37d5df2c0f64894297d623; \
        gh_sha=b1278c75107423d818f1937fd92cafc9e5e9b606631568f68d7fb816f5885a02 ;; \
      *) exit 1 ;; \
    esac; \
    mkdir -p tools/bin; \
    curl -fsSL --retry 3 -o ketch.tar.gz "https://github.com/1broseidon/ketch/releases/download/v${KETCH_VERSION}/ketch_${KETCH_VERSION}_linux_${ketch_arch}.tar.gz"; \
    echo "$ketch_sha  ketch.tar.gz" | sha256sum -c -; \
    tar -xzf ketch.tar.gz -C tools/bin ketch; \
    gh_dir="gh_${GH_VERSION}_linux_${TARGETARCH}"; \
    curl -fsSL --retry 3 -o gh.tar.gz "https://github.com/cli/cli/releases/download/v${GH_VERSION}/${gh_dir}.tar.gz"; \
    echo "$gh_sha  gh.tar.gz" | sha256sum -c -; \
    tar -xzf gh.tar.gz -C tools --strip-components=1 "$gh_dir/bin/gh"; \
    curl -fsSL --retry 3 -o mise.tar.gz "https://github.com/jdx/mise/releases/download/v${MISE_VERSION}/mise-v${MISE_VERSION}-linux-${mise_arch}.tar.gz"; \
    echo "$mise_sha  mise.tar.gz" | sha256sum -c -; \
    tar -xzf mise.tar.gz -C tools --strip-components=1 mise/bin/mise

RUN npm install --global --prefix /workspace/tools --no-audit --no-fund @earendil-works/pi-coding-agent@1.10.0

FROM base
# The upstream entrypoint only needs gosu when started as root.
RUN apt-get purge -y gosu

COPY --from=tools --chown=0:0 /workspace/tools/ /usr/local/
COPY --from=glab /usr/bin/glab /usr/local/bin/glab
USER 1000:1000
RUN test ! -w /usr/local/bin && test ! -w /usr/local/lib/node_modules \
    && pi --version && ketch --version && glab --version && gh --version && mise --version
