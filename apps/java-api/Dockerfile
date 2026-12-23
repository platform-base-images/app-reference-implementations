# syntax=docker/dockerfile:1
# Build stage — Maven available
FROM ghcr.io/platform-base-images/openjdk-base:1.0.46@sha256:bdcdc36518b7631a15ad74e1045f8ed67f54e2b26fe33da9dd483c248bc563cc AS builder
USER root
WORKDIR /app
COPY pom.xml .
ENV MAVEN_OPTS="-Dmaven.wagon.http.retryHandler.count=5 -Dmaven.wagon.http.retryHandler.requestSentEnabled=true"
RUN mvn -B -ntp dependency:go-offline -q
COPY src/ ./src/
RUN mvn -B -ntp package -DskipTests -q
USER nonroot

# Runtime stage — no shell, no Maven
FROM ghcr.io/platform-base-images/openjdk-base:1.0.44-distroless@sha256:0b30b5bfaae25dbfb5953612ed9da557a5f1c2e026c6402bad4196aa01bb7f5e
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
