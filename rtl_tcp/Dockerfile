ARG BUILD_FROM
FROM ${BUILD_FROM}

RUN apk add --no-cache rtl-sdr

COPY rootfs /
RUN chmod a+x /etc/services.d/rtl_tcp/run /etc/services.d/rtl_tcp/finish
