FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash ca-certificates curl dnsutils iproute2 less netcat-openbsd procps \
 && rm -rf /var/lib/apt/lists/* \
 && pip install --no-cache-dir getmail6==6.20.1

WORKDIR /app

COPY entrypoint.sh folders.py handoff.py /app/

ENTRYPOINT ["/app/entrypoint.sh"]
