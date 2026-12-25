# Node.js 22 LTS + Nginx Golden Image

A hardened, production-ready golden image combining Node.js 22 LTS runtime with Nginx unprivileged base.

## Features

- **Node.js 22 LTS**: Latest long-term support version with 5+ years of support
- **Nginx Unprivileged**: Runs as non-root user for enhanced security
- **Security Hardening**:
  - Non-root execution
  - Minimal attack surface (slim base, alpine where possible)
  - Regular security updates
  - Trivy vulnerability scanning included
- **Production Ready**:
  - Software Bill of Materials (SBOM) included
  - Security scan results archived
  - Automatic updates on main branch push

## Usage

### As a Base Image

```dockerfile
FROM ghcr.io/ci-tocd/citocd-golden-images/citocd-node-nginx:latest

# Copy your Node.js app
COPY --chown=nginx:nginx ./dist /usr/share/nginx/html

# Nginx will serve on port 8080
EXPOSE 8080
```

### In docker-compose.yml

```yaml
services:
  web:
    image: ghcr.io/ci-tocd/citocd-golden-images/citocd-node-nginx:latest
    ports:
      - "80:8080"
    volumes:
      - ./app:/app:ro
```

## Image Details

- **Registry**: `ghcr.io/ci-tocd/citocd-golden-images`
- **Image**: `citocd-node-nginx`
- **Tag**: `latest`
- **Base Images**:
  - Node.js: `node:22-alpine`
  - Nginx: `nginxinc/nginx-unprivileged:latest`

## Security Scanning

- **Trivy**: Automated vulnerability scanning for CRITICAL, HIGH severity
- **SBOM**: CycloneDX format available in GitHub Actions artifacts
- **Updates**: Automatically rebuilt weekly and on code changes

## Support

Maintained by CITOCD Organization
