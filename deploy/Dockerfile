# Enplay Docker 镜像：构建时按架构下载最新 Release 二进制
# 用法见仓库 README「Docker 部署」
FROM alpine:3.20

ARG TARGETARCH
# 可固定版本构建，例如 --build-arg ENPLAY_VERSION=v0.5.0-go.12；默认 latest
ARG ENPLAY_VERSION=latest

RUN apk add --no-cache ca-certificates tzdata wget \
    && case "$TARGETARCH" in \
         arm64|amd64) ;; \
         *) echo "unsupported arch: $TARGETARCH" >&2; exit 1 ;; \
       esac \
    && if [ "$ENPLAY_VERSION" = "latest" ]; then \
         URL="https://github.com/shanelIlIlI/Enplay/releases/latest/download/enplay-linux-${TARGETARCH}.gz"; \
       else \
         URL="https://github.com/shanelIlIlI/Enplay/releases/download/${ENPLAY_VERSION}/enplay-linux-${TARGETARCH}.gz"; \
       fi \
    && wget -q -O /tmp/enplay.gz "$URL" \
    && gunzip -c /tmp/enplay.gz > /usr/local/bin/enplay \
    && chmod +x /usr/local/bin/enplay \
    && rm -f /tmp/enplay.gz \
    && mkdir -p /data

ENV PORT=28097 \
    DATA_DIR=/data \
    ENPLAY_WATCHDOG_RESTART=1 \
    ENPLAY_UPDATE_BASE=https://github.com/shanelIlIlI/Enplay/releases/latest/download \
    TZ=Asia/Shanghai

VOLUME ["/data"]
EXPOSE 28097

# 注意：Docker 方式升级请重新 build，不要用面板在线更新（容器重建后会还原）
ENTRYPOINT ["/usr/local/bin/enplay"]
