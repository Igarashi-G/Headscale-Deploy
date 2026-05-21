FROM golang:latest AS builder

LABEL org.opencontainers.image.source https://github.com/yangchuansheng/ip_derper

WORKDIR /app

ARG IP_DERPER_REPO=https://github.com/yangchuansheng/ip_derper.git

# 拉取上游 ip_derper 仓库及其 tailscale 子模块，并移除 derper 的 ServerName 校验
RUN git clone --depth=1 --recurse-submodules --shallow-submodules "$IP_DERPER_REPO" /tmp/ip_derper && \
    cd /tmp/ip_derper/tailscale && \
    grep -q 'hi.ServerName != m.hostname' cmd/derper/cert.go && \
    sed -i '/hi.ServerName != m.hostname/,+2d' cmd/derper/cert.go && \
    cd /tmp/ip_derper/tailscale/cmd/derper && \
    CGO_ENABLED=0 /usr/local/go/bin/go build -buildvcs=false -ldflags "-s -w" -o /app/derper && \
    rm -rf /tmp/ip_derper

FROM ubuntu:20.04
WORKDIR /app

# ========= CONFIG =========
# - derper args
ENV DERP_ADDR :443
ENV DERP_HTTP_PORT 80
ENV DERP_HOST=127.0.0.1
ENV DERP_CERTS=/app/certs/
ENV DERP_STUN true
ENV DERP_VERIFY_CLIENTS false
# ==========================

# apt
RUN apt-get update && \
    apt-get install -y openssl curl

COPY build_cert.sh /app/
COPY --from=builder /app/derper /app/derper

# build self-signed certs && start derper
CMD bash /app/build_cert.sh $DERP_HOST $DERP_CERTS /app/san.conf && \
    /app/derper --hostname=$DERP_HOST \
    --certmode=manual \
    --certdir=$DERP_CERTS \
    --stun=$DERP_STUN  \
    --a=$DERP_ADDR \
    --http-port=$DERP_HTTP_PORT \
    --verify-clients=$DERP_VERIFY_CLIENTS
