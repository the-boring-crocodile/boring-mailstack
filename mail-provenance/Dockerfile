FROM python:3.15-alpine@sha256:0f9552bb28711333da16915ec146f5e6bb44a7fdac9ced15dc17c2e0206346dd

RUN mkdir -p /config

WORKDIR /app

COPY provenance.py /app/provenance.py

ENTRYPOINT ["python", "/app/provenance.py"]
