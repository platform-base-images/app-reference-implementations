# syntax=docker/dockerfile:1
FROM ghcr.io/platform-base-images/nginx-base:1.0.32@sha256:26e7b99f42bd5ad934c90f8e352e27ecc2b9862c5f666352dced76bc1672e22c
ARG BUILD_DATE
ARG GIT_REVISION
LABEL org.opencontainers.image.source="https://github.com/platform-base-images/app-reference-implementations"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.revision="${GIT_REVISION}"
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 8080
