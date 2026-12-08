FROM mcr.microsoft.com/devcontainers/python:3.11

RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential gdb \
    && rm -rf /var/lib/apt/lists/*
