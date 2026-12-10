FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl python3 qemu-system-x86 \
    && rm -rf /var/lib/apt/lists/*
