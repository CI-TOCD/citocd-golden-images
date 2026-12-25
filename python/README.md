# Python 3.12 LTS Golden Image

A hardened, production-ready golden image with Python 3.12 LTS.

## Features

- **Python 3.12 LTS**: Latest stable version with extended support until October 2028
- **Slim Base**: Minimal footprint with essential build tools
- **Security Hardening**:
  - Non-root user (appuser:1000)
  - Regular security updates
  - Build tools included for C extensions
  - Trivy vulnerability scanning included
- **Production Ready**:
  - Pre-upgraded pip, setuptools, wheel
  - Software Bill of Materials (SBOM) included
  - Security scan results archived
  - Automatic updates on main branch push

## Usage

### As a Base Image

```dockerfile
FROM ghcr.io/ci-tocd/citocd-golden-images/citocd-python:latest

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY ./app /app
CMD ["python", "app.py"]
```

### In docker-compose.yml

```yaml
services:
  api:
    image: ghcr.io/ci-tocd/citocd-golden-images/citocd-python:latest
    command: python app.py
    volumes:
      - ./app:/app:ro
```

## Image Details

- **Registry**: `ghcr.io/ci-tocd/citocd-golden-images`
- **Image**: `citocd-python`
- **Tag**: `latest`
- **Base Image**: `python:3.12-slim`
- **Non-root User**: `appuser` (UID: 1000)

## Pre-installed

- Python 3.12 (latest stable)
- pip (latest)
- setuptools (latest)
- wheel (latest)
- curl, ca-certificates
- Build tools for C extensions

## Security Scanning

- **Trivy**: Automated vulnerability scanning for CRITICAL, HIGH severity
- **SBOM**: CycloneDX format available in GitHub Actions artifacts
- **Updates**: Automatically rebuilt weekly and on code changes

## Support

Maintained by CITOCD Organization
