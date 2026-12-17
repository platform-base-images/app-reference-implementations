# syntax=docker/dockerfile:1
# Build stage — Maven available
FROM ghcr.io/platform-base-images/openjdk-base:1.0.43@sha256:bb6f6ac80174eac09169389d9f1fc6714c9c4471c5a9e0bc968d8230ef47b29c AS builder
USER root
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -q
COPY src/ ./src/
RUN mvn package -DskipTests -q
USER nonroot

# Runtime stage — no Maven
FROM ghcr.io/platform-base-images/openjdk-base:1.0.43@sha256:bb6f6ac80174eac09169389d9f1fc6714c9c4471c5a9e0bc968d8230ef47b29c
USER root
RUN apk upgrade --no-cache
USER nonroot
ARG BUILD_DATE
ARG GIT_REVISION
LABEL org.opencontainers.image.source="https://github.com/platform-base-images/app-reference-implementations"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.revision="${GIT_REVISION}"
WORKDIR /app
COPY --from=builder /app/target/java-api-1.0.0.jar app.jar
EXPOSE 8080
CMD ["-jar", "/app/app.jar"]
