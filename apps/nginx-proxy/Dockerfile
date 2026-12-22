# syntax=docker/dockerfile:1
FROM ghcr.io/platform-base-images/nginx-base:1.0.31@sha256:74e1f55f33cff48a6bb0872413c85add39680591e25adc4bf01dfecfe50740c5
ARG BUILD_DATE
ARG GIT_REVISION
LABEL org.opencontainers.image.source="https://github.com/platform-base-images/app-reference-implementations"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.created="${BUILD_DATE}"
LABEL org.opencontainers.image.revision="${GIT_REVISION}"
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 8080
