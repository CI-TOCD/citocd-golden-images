# Java 21 LTS golden image
FROM eclipse-temurin:21-jre-alpine

LABEL maintainer="CITOCD Organization"
LABEL version="1.0.0"
LABEL description="Hardened Java 21 LTS golden image for CITOCD applications"

RUN apk add --no-cache --upgrade \
    curl \
    ca-certificates \
    tini

# Create non-root user for running applications
RUN addgroup -g 1000 appgroup && \
    adduser -D -u 1000 -G appgroup appuser

# Health check endpoint
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

USER appuser

WORKDIR /app

# Use tini as init process for proper signal handling
ENTRYPOINT ["/sbin/tini", "--"]

CMD ["java", "-jar", "app.jar"]
