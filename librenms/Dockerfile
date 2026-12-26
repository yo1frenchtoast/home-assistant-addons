ARG BUILD_FROM
FROM ${BUILD_FROM}

RUN apk add --no-cache jq patch redis

# Changes to LibreNMS itself: the build fails if one no longer applies
COPY patches /tmp/patches
RUN cd /opt/librenms \
    && for p in /tmp/patches/*.patch; do patch -p1 -F0 < "$p" || exit 1; done \
    && chown librenms:librenms LibreNMS/OS/Routeros.php \
    && php -l LibreNMS/OS/Routeros.php \
    && rm -rf /tmp/patches

# LibreNMS caches its configuration while starting: ha-hook writes these settings
# earlier than that, and the base image empties its own config.d
RUN mkdir /opt/librenms/ha-config.d \
    && echo 'foreach (glob("/opt/librenms/ha-config.d/*.php") as $filename) include $filename;' >> /opt/librenms/config.php

# /dev/log belongs to the host: only receive messages from the network
RUN sed -i '/^ *system();$/d' /etc/syslog-ng/syslog-ng.conf \
    && ! grep -q 'system()' /etc/syslog-ng/syslog-ng.conf

COPY rootfs /
RUN chmod a+x /etc/s6-overlay/scripts/ha-* /etc/s6-overlay/s6-rc.d/redis/run

# Runs before the services are started, then calls the hook of the base image
ENV S6_STAGE2_HOOK="/etc/s6-overlay/scripts/ha-hook"

# The first start creates the whole database
HEALTHCHECK --start-period=15m --timeout=10s \
  CMD /usr/local/bin/healthcheck
