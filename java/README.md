# Java 21 LTS Golden Image

A hardened, production-ready golden image with Java 21 LTS runtime.

## Features

- **Java 21 LTS**: Long-term support version with 8+ years of support (until September 2031)
- **JRE Only**: Lightweight runtime-only image (no compiler)
- **Alpine Base**: Minimal attack surface and fast startup
- **Security Hardening**:
  - Non-root user (appuser:1000)
  - Regular security updates
  - Trivy vulnerability scanning included
- **Production Ready**:
  - Tini init system for proper signal handling
  - Health check endpoint support
  - Software Bill of Materials (SBOM) included
  - Security scan results archived
  - Automatic updates on main branch push

## Usage

### As a Base Image

```dockerfile
FROM ghcr.io/ci-tocd/citocd-golden-images/citocd-java:latest

COPY ./target/app.jar /app/app.jar

# Health check for Kubernetes
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

EXPOSE 8080
```

### In docker-compose.yml

```yaml
services:
  api:
    image: ghcr.io/ci-tocd/citocd-golden-images/citocd-java:latest
    ports:
      - "8080:8080"
    volumes:
      - ./target/app.jar:/app/app.jar:ro
    environment:
      - JAVA_OPTS=-Xmx512m
```

### In Kubernetes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: java-app
spec:
  containers:
  - name: app
    image: ghcr.io/ci-tocd/citocd-golden-images/citocd-java:latest
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
```

## Image Details

- **Registry**: `ghcr.io/ci-tocd/citocd-golden-images`
- **Image**: `citocd-java`
- **Tag**: `latest`
- **Base Image**: `eclipse-temurin:21-jre-alpine`
- **Non-root User**: `appuser` (UID: 1000)

## Pre-installed

- Java 21 LTS (JRE only)
- curl (for health checks)
- ca-certificates (for HTTPS)
- tini (init system for proper signal handling)

## Security Scanning

- **Trivy**: Automated vulnerability scanning for CRITICAL, HIGH severity
- **SBOM**: CycloneDX format available in GitHub Actions artifacts
- **Updates**: Automatically rebuilt weekly and on code changes

## Support

Maintained by CITOCD Organization
