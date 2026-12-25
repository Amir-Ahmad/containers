FROM public.ecr.aws/lts/ubuntu:26.04

RUN apt-get update \
    && apt-get install -y \
    openssh-server \
    jq \
    unzip \
    curl \
    vim \
    git \
    netcat-openbsd \
    mktorrent \
    ncdu \
    tree \
    ffmpeg \
    fd-find \
    sudo \
    && ln -s /usr/bin/fdfind /usr/local/bin/fd \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /var/run/sshd /config \
    && rm /etc/ssh/*key*

# Ubuntu 26.04 ships with a default user occupying UID/GID 1000.
RUN userdel -r ubuntu

COPY ./images/openssh/sshd_config /etc/ssh/sshd_config
COPY ./images/openssh/entrypoint.sh /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
