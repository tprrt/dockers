# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2020-2026 Thomas Perrot <thomas.perrot@tupi.fr>

FROM alpine:3.24

LABEL maintainer="Thomas Perrot thomas.perrot@tupi.fr"

RUN apk add --no-cache bash build-base clang clang-dev cmake dumb-init file gdb linux-headers strace

RUN adduser -D devuser

USER devuser

ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["/bin/bash"]
