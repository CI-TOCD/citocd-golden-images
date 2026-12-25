# Python 3.12 LTS golden image
FROM python:3.12-slim

LABEL maintainer="CITOCD Organization"
LABEL version="1.0.0"
LABEL description="Hardened Python 3.12 golden image for CITOCD applications"

RUN apt-get update && apt-get upgrade -y && apt-get install -y \
    curl \
    ca-certificates \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get clean && \
    apt-get autoclean && \
    apt-get autoremove -y

# Create non-root user for running applications
RUN useradd -m -u 1000 appuser

# Upgrade pip, setuptools, wheel
RUN pip install --no-cache-dir --upgrade pip setuptools wheel

USER appuser

WORKDIR /app

CMD ["python"]
