# syntax=docker/dockerfile:1
FROM ghcr.io/platform-base-images/nginx-base:1.0.29@sha256:05b70c546ed358726b7f93e05963896330feff2c9485e6d395bf855ca2c78aaf
ARG BUILD_DATE
ARG GIT_REVISION
LABEL org.opencontainers.image.source="https://github.com/platform-base-images/app-reference-implementations"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.revision="${GIT_REVISION}"
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 8080
