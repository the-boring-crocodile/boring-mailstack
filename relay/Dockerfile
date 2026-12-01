FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e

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
