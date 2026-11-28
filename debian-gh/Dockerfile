# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2020-2026 Thomas Perrot <thomas.perrot@tupi.fr>

FROM debian:trixie-slim AS builder

LABEL maintainer="Thomas Perrot thomas.perrot@tupi.fr"

RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
	ca-certificates \
	wget \
	gnupg \
	locales \
    && apt-get -y autoremove --purge \
    && apt-get -y clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* \
    && echo -n "UTC" > /etc/timezone \
    && dpkg-reconfigure -f noninteractive tzdata \
    && apt-get -y purge locales-all \
    && dpkg-reconfigure -f noninteractive locales \
    && echo "en_US.UTF-8 UTF-8" > /etc/locale.gen \
    && echo "en_US.UTF-8 UTF-8" > /etc/default/locale \
    && locale-gen en_US.UTF-8 \
    && update-locale

RUN wget --secure-protocol=TLSv1_2 --max-redirect=0 -q \
        https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        -O /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list

FROM debian:trixie-slim

LABEL maintainer="Thomas Perrot thomas.perrot@tupi.fr"

RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends ca-certificates \
    && apt-get -y clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/share/keyrings/githubcli-archive-keyring.gpg /usr/share/keyrings/githubcli-archive-keyring.gpg
COPY --from=builder /etc/apt/sources.list.d/github-cli.list /etc/apt/sources.list.d/github-cli.list

RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
	bash \
	dumb-init \
	gh \
	locales \
    && apt-get -y autoremove --purge \
    && apt-get -y clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* \
    && echo -n "UTC" > /etc/timezone \
    && dpkg-reconfigure -f noninteractive tzdata \
    && apt-get -y purge locales-all \
    && dpkg-reconfigure -f noninteractive locales \
    && echo "en_US.UTF-8 UTF-8" > /etc/locale.gen \
    && echo "en_US.UTF-8 UTF-8" > /etc/default/locale \
    && locale-gen en_US.UTF-8 \
    && update-locale

RUN useradd -m devuser

USER devuser

RUN mkdir /home/devuser/.ssh \
    && echo "PubkeyAcceptedAlgorithms +ssh-rsa" >> /home/devuser/.ssh/config \
    && echo "ServerAliveInterval 5" >> /home/devuser/.ssh/config \
    && echo "UpdateHostKeys yes" >> /home/devuser/.ssh/config \
    && echo "StrictHostKeyChecking accept-new" >> /home/devuser/.ssh/config \
    && chmod 600 /home/devuser/.ssh/config

ENTRYPOINT ["dumb-init", "--"]
CMD ["/bin/bash"]
