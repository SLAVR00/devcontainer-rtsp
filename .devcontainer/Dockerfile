# Use a lightweight Ubuntu image as a base
FROM mcr.microsoft.com/devcontainers/base:ubuntu

# Set mediamtx version
ARG MEDIAMTX_VERSION="v1.13.1"
ENV MEDIAMTX_VERSION=${MEDIAMTX_VERSION}

# Set the working directory
WORKDIR /app

# Install dependencies, download and extract mediamtx
RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    wget \
    && wget https://github.com/bluenviron/mediamtx/releases/download/${MEDIAMTX_VERSION}/mediamtx_${MEDIAMTX_VERSION}_linux_amd64.tar.gz \
    && tar -zxvf mediamtx_${MEDIAMTX_VERSION}_linux_amd64.tar.gz \
    # Clean up downloaded files and packages
    && rm mediamtx_${MEDIAMTX_VERSION}_linux_amd64.tar.gz \
    && rm -f LICENSE README.md \
    && apt-get purge -y --auto-remove wget \
    && rm -rf /var/lib/apt/lists/*
