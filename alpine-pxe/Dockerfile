# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2020-2026 Thomas Perrot <thomas.perrot@tupi.fr>

FROM alpine:3.24

LABEL maintainer="Thomas Perrot thomas.perrot@tupi.fr"

RUN apk add --no-cache \
    bash \
    dnsmasq \
    dumb-init \
    iptables \
    syslinux \
    tar \
    wget

RUN mkdir -p /tftp/pxelinux.cfg \
    && cp /usr/share/syslinux/pxelinux.0 /tftp/pxelinux.0 \
    && cp /usr/share/syslinux/ldlinux.c32 /tftp/ldlinux.c32

COPY pxelinux.sh /usr/local/bin/pxelinux.sh
RUN chmod +x /usr/local/bin/pxelinux.sh

# DHCP
EXPOSE 67/udp
# BOOTP
EXPOSE 68/udp
# TFTP
EXPOSE 69/udp
# PXE
EXPOSE 4011/udp

WORKDIR /tftp

ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["pxelinux.sh"]
