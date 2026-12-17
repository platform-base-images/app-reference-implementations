# syntax=docker/dockerfile:1
FROM ghcr.io/platform-base-images/nginx-base:1.0.28@sha256:b07e5617fac4dd52d83b2626e63e4d35eaaa9e0be4773a315a27732ba56dcad7
USER root
RUN apk upgrade --no-cache
USER nginx
ARG BUILD_DATE
ARG GIT_REVISION
LABEL org.opencontainers.image.source="https://github.com/platform-base-images/app-reference-implementations"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.revision="${GIT_REVISION}"
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 8080
