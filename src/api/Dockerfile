ARG BUILDER_BASE_IMAGE
ARG BASE_PROD_IMAGE

# Stage 1 - builder
FROM golang:1.26-trixie AS builder

# Maintainer
LABEL maintainer="Brennan Brouillette <brennan.brouillette@computationalgenomics.ca>"

WORKDIR /build

COPY . .
    
# Build gohan api
RUN go mod vendor && \
    go build -ldflags="-s -w" -o gohan_api

FROM ghcr.io/bento-platform/bento_base_image:plain-debian-2026.12.18.2044

# Debian updates
#  - tabix for indexing VCFs
#  - other base dependencies provided by the base image
RUN apt-get update -y && \
    apt-get upgrade -y && \
    apt-get install -y tabix && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy pre-built executable from builder stage
COPY --from=builder /build/gohan_api .

# Copy static workflow files
COPY workflows/*.wdl /app/workflows/

# Use base image entrypoint to set up user & gosu exec the command below
# Run
CMD [ "/app/gohan_api" ]
