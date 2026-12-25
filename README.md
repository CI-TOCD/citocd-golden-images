Golden Base Images for CITOCD
=============================

Repository for creating and maintaining hardened, production-ready base images for CITOCD deployments.

Directory Structure
===================

nginx-unprivileged/
  - Hardened Nginx unprivileged base image
  - Security patches applied
  - Minimal dependencies
  - Non-root execution

Images
======

All images are:
- Built with security hardening
- Scanned with Trivy for vulnerabilities
- Versioned and tagged
- Pushed to GitHub Container Registry (GHCR)

Usage
=====

Base Application Images:

FROM ghcr.io/CI-TOCD/citocd-nginx:latest

Versioning
==========

Format: v{major}.{minor}.{patch}
  v1.0.0 = Initial stable release
  v1.0.1 = Security patch
  v1.1.0 = Feature or dependency update

Tags:
  v{version} = Specific version
  latest = Always newest version

Building
========

GitHub Actions automatically:
1. Build base images
2. Scan with Trivy
3. Push to GHCR on success

Manual Build:
  docker build -t citocd-nginx:latest nginx-unprivileged/

Pushing to GHCR:
  docker tag citocd-nginx:latest ghcr.io/CI-TOCD/citocd-nginx:latest
  docker push ghcr.io/CI-TOCD/citocd-nginx:latest

Maintenance
===========

Security Updates:
- Monitor base image updates
- Apply patches as needed
- Increment patch version
- Rebuild and test
- Push new version

Dependencies:
- Track all package versions
- Document vulnerabilities
- Plan regular updates
- Schedule maintenance windows

Storage
=======

GHCR Storage Limit: 500 MB (free tier)
Estimated Usage:
  - Single nginx image: 100-120 MB
  - Multiple versions: 300-400 MB
  - Comfortable within limits

Troubleshooting
===============

Trivy Scan Failures:
  - Review SARIF reports
  - Identify critical vulnerabilities
  - Apply patches or accept with documentation
  - Retry build

Build Failures:
  - Check Docker build logs
  - Verify base image availability
  - Check GHCR authentication
  - Review GitHub Actions secrets

Contributing
============

Changes to golden images require:
1. Documentation of changes
2. Trivy security scan
3. Version increment
4. Test in application repo
5. Deployment validation

License
=======

Internal use only - CITOCD Organization
