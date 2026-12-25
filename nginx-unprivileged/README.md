Nginx Unprivileged Golden Image
===============================

Purpose
=======

Hardened, production-ready base image for Nginx deployments.
Provides security-patched foundation for CITOCD web applications.

Specifications
==============

Base Image: nginxinc/nginx-unprivileged:latest
OS: Debian
User: nginx (UID 101, non-root)
Port: 8080 (non-privileged)
Size: Minimal (~100 MB)

Security Features
=================

Non-Root Execution:
  - Runs as unprivileged user (UID 101)
  - Cannot escalate privileges
  - Reduced attack surface

Package Management:
  - All packages updated to latest
  - Security patches applied
  - Unnecessary packages removed
  - Cache cleaned

Hardening Steps:
  - apt-get update and upgrade
  - Remove build tools
  - Clean apt cache
  - Minimal final layer

Building
========

Build Command:
  docker build -t citocd-nginx:latest .

Build with Version Tag:
  docker build -t citocd-nginx:v1.0.0 .

Building and Pushing to GHCR:
  docker build -t ghcr.io/CI-TOCD/citocd-nginx:latest .
  docker push ghcr.io/CI-TOCD/citocd-nginx:latest

Security Scanning
=================

Trivy Scan Command:
  trivy image citocd-nginx:latest

Expected Results:
  - Minimal critical vulnerabilities
  - Documented and monitored
  - Regular updates to address issues

Usage
=====

In Application Dockerfile:

FROM ghcr.io/CI-TOCD/citocd-nginx:latest
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]

Port Mapping
============

Container Port: 8080
Host Port: Configure in deployment
Nginx runs on 8080 (non-privileged requirement)

Reverse Proxy Setup:
  - Map external port 80 to container 8080
  - Use Cloudflare/load balancer for port forwarding
  - Application accessible on standard HTTP port

Maintenance
===========

Update Frequency: Monthly
Update Process:
  1. Build new image
  2. Run Trivy scan
  3. Review results
  4. If passing: Increment version
  5. Push to GHCR
  6. Update application repo reference
  7. Test in staging
  8. Deploy to production

Vulnerabilities
===============

Known Issues:
  - Track via GitHub Issues
  - Document in release notes
  - Monitor vendor patches
  - Apply updates as available

Reporting:
  - Trivy scan generates SARIF reports
  - Reports archived for compliance
  - Trend analysis over time

Versioning
==========

Current Version: 1.0.0

Version History:
  v1.0.0 - Initial stable release

Tags in GHCR:
  - ghcr.io/CI-TOCD/citocd-nginx:v1.0.0
  - ghcr.io/CI-TOCD/citocd-nginx:latest

License
=======

Internal use only - CITOCD Organization
Based on official Nginx Inc unprivileged image
