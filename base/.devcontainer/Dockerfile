# ベースイメージ
FROM mcr.microsoft.com/devcontainers/base:ubuntu

# パッケージ ---
RUN apt-get update && \
    apt-get install -y build-essential && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /workspace/base
WORKDIR /workspace/base

