FROM stalwartlabs/cli:2.0.0@sha256:8588aa3ea88ed740f83292ab37760869541df3da39cd1c8e6494fb43ece888c9 AS stalwart-cli

FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      dnsutils \
      iproute2 \
      less \
      netcat-openbsd \
      procps \
 && rm -rf /var/lib/apt/lists/*

COPY --from=stalwart-cli \
     /usr/local/bin/stalwart-cli \
     /usr/local/bin/stalwart-cli

RUN pip install --no-cache-dir PyYAML==6.0.3

WORKDIR /app

COPY init.sh /usr/local/bin/mailstack-init
RUN chmod 755 /usr/local/bin/mailstack-init

CMD ["/usr/local/bin/mailstack-init"]
