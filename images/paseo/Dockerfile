FROM registry.k8s.io/kubectl:v1.38.0@sha256:7e9c684fa950b451d3e0a1a70f58ed5896873280819abdf83987bddbac65e9c5 AS kubectl
FROM registry.gitlab.com/gitlab-org/cli:v1.141.0@sha256:81ed73eacd1fd9d95a5d2e2b259f915beed16a5e8d9d7a5e13f63976ec696578 AS glab
FROM ghcr.io/getpaseo/paseo:0.22.4@sha256:08484d62f217e968f5e473b2cf0ba79f98ae95b0e3df036714e2dc813f1a81b6 AS base

FROM base AS tools
USER 1000:1000
ARG TARGETARCH
ARG GH_VERSION=2.108.0
ARG KETCH_VERSION=0.22.1
ARG MISE_VERSION=2026.12.15
RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) ketch_arch=x86_64; mise_arch=x64; \
        mise_sha=9dc994017cf6af3c8f73cd9ab06539bc76282561259d6b34af4577e36a08eaec; \
        ketch_sha=8647e5818a98fbf7160958ccb14454359a5034994046046fc7266e07fc7620ff; \
        gh_sha=09e70fd99387e52be0194131aafbac111d3404970ccc0a936f77654bba5f691e ;; \
      arm64) ketch_arch=arm64; mise_arch=arm64; \
        mise_sha=325f3dc74db7a37945af0468d0a37b08af5fa30f29c81b765c53e1d4e812488b; \
        ketch_sha=32c166fb2efdda5378312e5db151fd98f7e9603b7511b69d8cdb179c12db0ee1; \
        gh_sha=46bb1b078dc84ce817b6a14dc1eeb3e1d7c7e6c16f61a84b73ed8a2f4466df02 ;; \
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

RUN npm install --global --prefix /workspace/tools --no-audit --no-fund @earendil-works/pi-coding-agent@1.11.0

FROM base
# The upstream entrypoint only needs gosu when started as root.
RUN apt-get purge -y gosu

# Agents inherit PATH directly, but /etc/profile resets it for login shells.
ENV PATH="/home/paseo/.local/share/mise/shims:${PATH}"
RUN echo 'if [ "$(id -u)" = 1000 ]; then export PATH="/home/paseo/.local/share/mise/shims:$PATH"; fi' > /etc/profile.d/mise.sh

COPY --from=tools --chown=0:0 /workspace/tools/ /usr/local/
COPY --from=glab /usr/bin/glab /usr/local/bin/glab
COPY --from=kubectl /bin/kubectl /usr/local/bin/kubectl
USER 1000:1000
RUN test ! -w /usr/local/bin && test ! -w /usr/local/lib/node_modules \
    && pi --version && ketch --version && glab --version && gh --version && mise --version \
    && kubectl version --client
