FROM stalwartlabs/cli:2.0.2@sha256:93ff3e9728aceea26862931ff073457a2252594633ae7a57d5583baab20e2a98 AS stalwart-cli

FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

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
