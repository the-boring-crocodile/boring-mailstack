FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash ca-certificates curl dnsutils iproute2 less netcat-openbsd procps \
 && rm -rf /var/lib/apt/lists/* \
 && pip install --no-cache-dir getmail6==6.20.1

WORKDIR /app

COPY entrypoint.sh folders.py handoff.py /app/

ENTRYPOINT ["/app/entrypoint.sh"]
