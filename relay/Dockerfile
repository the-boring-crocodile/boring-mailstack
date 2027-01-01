FROM debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && echo "postfix postfix/mailname string mailstack.local" | debconf-set-selections \
 && echo "postfix postfix/main_mailer_type string 'No configuration'" | debconf-set-selections \
 && apt-get install -y --no-install-recommends \
      postfix \
      libsasl2-modules \
      ca-certificates \
      bash \
 && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/mail-relay

ENTRYPOINT ["/usr/local/bin/mail-relay"]
