FROM nginxinc/nginx-unprivileged:latest

LABEL maintainer="CITOCD Organization"
LABEL version="1.0.0"
LABEL description="Hardened Nginx unprivileged base image for CITOCD applications"

USER root

RUN apt-get update && apt-get upgrade -y && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get clean && \
    apt-get autoclean && \
    apt-get autoremove -y

USER nginx

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
