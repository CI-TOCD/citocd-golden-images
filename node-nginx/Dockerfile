# Node.js 22 LTS + Nginx golden image
FROM node:22-alpine AS builder

WORKDIR /app
RUN apk add --no-cache python3 make g++ curl ca-certificates

# Final stage: Nginx + Node runtime
FROM nginxinc/nginx-unprivileged:latest

LABEL maintainer="CITOCD Organization"
LABEL version="1.0.0"
LABEL description="Hardened Node.js 22 LTS + Nginx golden image for CITOCD web applications"

USER root

# Install Node.js 22 LTS runtime
RUN apt-get update && apt-get upgrade -y && apt-get install -y \
    curl \
    ca-certificates \
    gnupg \
    lsb-release \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get update && apt-get install -y nodejs && \
    apt-get clean && \
    apt-get autoclean && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*

USER nginx

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
