FROM rust:1-bookworm@sha256:2c873f08f668851095c2df73442a1a3097ba696d5a3ad46b05b52b69cf6b2e19 AS builder

WORKDIR /build

COPY Cargo.toml Cargo.lock ./
COPY src ./src

# Two jobs: a parallel Rust build under a per-user pids limit (rootless
# Docker in the lab) took the daemon down once.
ENV CARGO_BUILD_JOBS=2

RUN cargo build --release --locked

# resieve-watch (compose service): the watcher and resieve, which it runs
# (also by hand: tools/resieve).
FROM debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c AS watch

RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder \
    /build/target/release/mailstack-resieve \
    /usr/local/bin/mailstack-resieve
COPY watch.py /usr/local/bin/resieve-watch

ENTRYPOINT ["python3", "/usr/local/bin/resieve-watch"]
