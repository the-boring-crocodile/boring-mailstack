FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

RUN mkdir -p /config

WORKDIR /app

COPY bridge.py /app/bridge.py

CMD ["python3", "/app/bridge.py"]
