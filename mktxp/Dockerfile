ARG BUILD_FROM
FROM ${BUILD_FROM}

ARG MKTXP_VERSION=2.2.0

RUN apk add --no-cache python3 py3-pip \
    && python3 -m venv /opt/mktxp \
    && /opt/mktxp/bin/pip install --no-cache-dir "mktxp==${MKTXP_VERSION}"

COPY rootfs /
RUN chmod a+x /etc/services.d/mktxp/run /etc/services.d/mktxp/finish /usr/local/bin/mktxp-gen-config
